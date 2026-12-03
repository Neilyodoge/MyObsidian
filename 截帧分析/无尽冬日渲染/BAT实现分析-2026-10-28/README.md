# 无尽冬日 BAT：运行时证据与复刻说明

记录时间：2026-10-28。APK 1.16.12 / versionCode 147；运行时来自用户提供的 MuMu 场景，抓帧来自同目录的三份 RDC。目的：明确机制，指导 TopHeroes 的 GPU Skin + Texture 方案取舍。本次没有接入或修改 TopHeroes 运行时代码。

**已能重建核心链路：CPU 推进动作时间 → 写每实例纹理坐标 → 顶点 Shader 读骨骼矩阵 → 蒙皮 → MeshRenderer 绘制；少量挂点由 CPU/Job 单独更新。**

发布 APK 不包含原 Editor 烘焙源码。本文区分“直接读到”“由数据推断”“复刻建议”，不把空方法声明当作恢复出的 C# 源码，也不把包内其他旧动画框架混进当前路径。

## 证据范围与可靠性

- **运行时直接证据**：解密后的 IL2CPP 元数据、ARM64 方法体，2 个活跃 AvatarRig、2 份配置、7 个动作及一个挂点 Job 组。两对象 visible/playing/UseJobSystem 均为 true，挂点数量分别为 0、2。
- **GPU 直接证据**：三个 RDC 的绘制、Shader、纹理格式、Sampler、顶点流、实例常量；代表 Shader 为 ResourceId::42738。
- **热更校验**：补充检查的 116 个不同方法补丁编号均未命中当前 IFix wrapper。此前还检查了 Avatar/Instancing 相关方法。只能说明所查方法未被该机制替换，不能说整个游戏没有热更。
- **RDC 与运行时不是同一时刻**：RDC 捕获版本未经同版本校验，内容是大世界/行军；不能扩展成“所有英雄、战斗、机型都一样”。
- **不是性能基准**：MuMu ARM64 翻译与 Vulkan/ANGLE 抓帧不能代表骁龙 450 原生 GPU 耗时。采样次数指 Shader 指令层面的纹理采样，不等于物理显存事务数。
- 本次没有向目标进程写内存、注入代码或修改游戏资源。Root 保持用户授权开启状态。

[运行时快照](evidence/avatar-runtime-snapshot.json) · [开关与补丁检查](evidence/runtime-update-settings.json) · [离线核对](evidence/offline-validation.json) · [代表 VS](evidence/event173-vs.txt)

## 1. 当前真正使用的类

当前两对象运行的是 CenturyGame.GameFramework.AvatarRig：

| 类 | 已确认职责 |
| --- | --- |
| AvatarRigConfig | 纹理、动作区间/时长/循环/接续、骨骼名、Bindposes 区间、CPU 挂点区间 |
| AvatarRig | 播放状态、时间、事件、MaterialPropertyBlock、挂点索引 |
| AvatarRigUpdater | 统一持有活跃对象，受 ExTimer 调度；先更新动画，再更新挂点组 |
| AvatarRigBoneGroup | 按 CPU 纹理分组，维护挂点 TransformAccessArray 与任务 |
| AvatarBoneTransformJob | 读 half4 矩阵，写挂点局部位置、旋转和缩放 |
| VisibleController | 按可见状态控制目标；对 AvatarRig 使用 ControllerVisible 接口 |
| VisibleControllerMgr | 另有分批视锥检测代码；当前读取的类型槽未初始化，不能认定本场景使用 |

包里还存在 GPUAnimator / GPUAnimatorMgr / MultiMatInstanceMgr / InstanceBatch 等另一套实现，有 CrossFade 字段及 1023 批次数组。当前相关类型槽未初始化，GPUAnimator.RegisterMultiMatInst 还是空实现。**不能用它们解释当前 AvatarRig 的动作切换或批次上限。**

另一个 AvatarInstancingObject 关联 AvatarSpriteConfig，不能仅凭名字把它当骨骼 BAT 的实例化管理器。

~~~mermaid
flowchart TD
    A["游戏逻辑调用 Play / Speed / Stop"] --> B["AvatarRig：当前动作与时间"]
    T["ExTimer：统一调度"] --> U["AvatarRigUpdater"]
    U --> B
    B --> O["_Offset.xy：Bindpose 坐标<br/>_Offset.zw：动作采样坐标"]
    O --> M["MeshRenderer + MaterialPropertyBlock"]
    M --> S["顶点 Shader：读 B、G，计算 G × B"]
    S --> D["实例化绘制"]
    B --> K["CPU 挂点采样索引"]
    K --> J["按纹理分组的 Transform Job"]
    J --> H["少量挂点 Transform"]
    V["VisibleController"] --> E["AvatarRig.enabled"]
    E --> U
~~~

实例化绘制由 RDC 证实；已查 AvatarRig 本身没有直接提交 DrawMeshInstanced。完整 Unity 原生批次提交调用栈尚未恢复，不能把它包装成已还原的自写 C# 批处理器。

## 2. B、G 和纹理到底存什么

**B 是固定的绑定逆变换，G 是动作某时刻的骨骼变换。它们不是前后两帧。**

用列向量写：

    p_object = Σ weight_b × [G_b(t) × B_b × float4(p_bind, 1)].xyz
    p_world  = ObjectToWorld × float4(p_object, 1)
    p_clip   = ViewProjection × p_world

复刻可采用这一套明确坐标约定：

    B_b    = inverse(BoneWorldAtBind) × RendererWorldAtBind
    G_b(t) = inverse(RendererWorld(t)) × BoneWorld(t)

这是可实现同类格式的标准约定。Shader 直接证明的是两组仿射矩阵相乘后变换顶点；原 Editor 的根节点、导入轴与根运动处理没有完整证据。烘焙必须保证 B、G、Mesh 顶点使用同一约定。

**代表骨骼纹理：**

- RGBA16F，每通道 half，1 mip，每 texel 8 字节。
- 每骨骼横向占 3 个 texel，存 3×4 矩阵的三行；隐含末行为 (0,0,0,1)。
- 代表样本第 0 行存 B，后续按动作堆放 G。类支持选择其他 B 区域，不应硬编码所有资源只有第 0 行。
- 宽度通常为 3×骨骼槽数，支持横向区间偏移。
- 顶点索引、权重与骨骼槽必须对应，不能只凭名字相同直接共享。

纹理 W×H，动作从 rowStart 开始，共 N 个样本：

    bindUV = ((bindStartX+0.5)/W, (bindRow+0.5)/H)
    xOffset = (animStartX+0.5)/W
    yOffset = (rowStart+0.5)/H
    yLength = (N-1)/H

运行时真实公式：

    normalized = currentTime / clip.duration
    _Offset = (bindUV.x, bindUV.y,
               clip.xOffset,
               clip.yOffset + normalized*clip.yLength)

骨骼 b 的第 r 行矩阵：

    B_uv = (_Offset.x + (3*b+r)/W, _Offset.y)
    G_uv = (_Offset.z + (3*b+r)/W, _Offset.w)
    r = 0,1,2

**N 个样本只有 N−1 个间隔。** 首末时刻因此都落在本动作首末 texel 中心，避免跨到相邻动作。两个活对象的 _Offset.w 离线重算误差约 3.37e−9、4.83e−9，符合单精度运算差异。

## 3. Shader 插值与采样

代表 VS 输入：位置 float3、UV half2、骨骼索引 float4、权重 half4。最多循环 4 项，只处理 weight>0。

每有效骨骼读 B 的 3 texel 和 G 的 3 texel，再算 G×B：

| 有效权重数 | 目标代表 VS 的采样指令数 | 预乘 BG 后同类单姿态路径 |
| --- | ---: | ---: |
| 1 | 6 | 3 |
| 2 | 12 | 6 |
| 4 | 24 | 12 |

不含其他贴图、其他 Pass 或双姿态混合。Cache 会复用相邻顶点数据，不能把次数直接乘 texel 大小当作实测带宽。

**时间插值靠 Sampler：**

- Linear：G 的 V 坐标处于两行之间，纹理单元线性插值矩阵分量。Shader 没有另外显式读取两帧做 lerp。
- Point：取离散姿态，代表代码没有补做平滑插值。
- 三份抓帧里两种 Sampler 都存在，不能概括成“高配 Linear、低配 Point”。
- 代表资源实际使用 Wrap；复刻建议 Clamp，同时严格限制动作行范围。这是建议，并非目标现状。
- 矩阵插值不等价于 Animator 的局部四元数插值、层级求解、IK 或状态混合，大旋转、缩放等可能有中间姿态差异。

代表 VS **只蒙皮位置，没有法线/切线输入与蒙皮**。TopHeroes 要保留描边和已有光照，不能据此删除需要的法线逻辑；两项目的渲染负载不同。

[HLSL 参考](ReferenceCore.hlsl.txt) 是依据上述布局重新写的可读核心，不是原作者源码。

## 4. 动作长度与实际样本数

当前内存配置如下。GPU 宽高由 UV 反推；第一个对象 CPU 纹理也为 48×436。冰龟 CPU 纹理另为 6×314，不能用它解读 GPU 动作 UV。

| 配置 | 动作 | 时长（秒） | GPU 行范围（含首末） | 间隔 | 样本数 |
| --- | --- | ---: | --- | ---: | ---: |
| 16 槽配置 | idle | 2.333333 | 1–57 | 56 | 57 |
| 16 槽配置 | attack | 1.466667 | 58–93 | 35 | 36 |
| 16 槽配置 | die | 1.166667 | 94–122 | 28 | 29 |
| 16 槽配置 | idle2 | 13.000001 | 123–435 | 312 | 313 |
| 冰龟 | attack | 1.933333 | 1–47 | 46 | 47 |
| 冰龟 | die | 3.066667 | 48–121 | 73 | 74 |
| 冰龟 | idle | 8.033334 | 122–314 | 192 | 193 |

7 个动作都满足 N=floor(duration×24)+1，**符合约 24 FPS 烘焙**，不是 CPU 更新间隔决定的样本数。

它们不能唯一确定原始采样时刻：按 i/24 采样截尾，还是将这些样本均匀铺到完整 duration、末帧是否特殊处理，仍需原烘焙代码或原动画逐帧对应。也不能推广成“全游戏固定 24 FPS”。

自己的烘焙器建议明确契约：

    fps = 原 AnimationClip.frameRate
    N = max(2, ceil(duration*fps)+1)
    sampleTime(i) = duration*i/(N-1), i=0..N-1

这样覆盖完整终点，间隔不大于 1/fps；这是复刻工程建议，不严格复现目标 floor 样本数。若专门复现观察到的样本数则用 floor 规则，仍明确首末采样时刻。不要为追逐插值误差阈值无限加帧。

## 5. CPU 播放流程

AvatarRigUpdater.CoTime=0.033333335 秒，构造时注册 ExTimer：

    OnCoTimer(dt)
      -> UpdateAvatar(dt)
          -> 每个活跃 AvatarRig.OnUpdate(dt)
      -> UpdateBones()
          -> 每个 AvatarRigBoneGroup.Update()

**1/30 秒是调度配置，不保证每秒恰好 30 次，也不是骨骼图帧率。**

CoTimerManager 累积 Time.deltaTime，达到所有节点中的最小间隔才遍历；各节点另有 CoRecord，达到自己的 CoTime 时减一次 CoTime 并回调一次。该方法没有 while 补多次，传给 OnCoTimer 的是本次管理器 dt，非固定 1/30。不能把它描述成完全等同 FixedUpdate，也不建议逐字照抄通用定时器。

真实动作行为：

1. Play(name,ratio)：找动作、playing=true、时间=duration×ratio，准备事件游标，设置 _Offset.z，立即更新姿态。
2. OnUpdate(dt)：仅 playing=true 时 currentTime+=speed×dt。
3. 循环到末尾：Mathf.Repeat 回卷。
4. PlayOnce：处理结束前事件，停在 duration。
5. 非循环：根据动作 autoPlayNext、组件 AutoPlayNextAnimation、transitions/defaultAnim 决定接续，否则停末帧。
6. UpdateAnimation：写 _Offset.w，向各 Renderer 写 MPB，然后更新挂点索引与事件。
7. transitions 是动作名到下一动作名，**没有前动作姿态、混合权重和 CrossFade 时长输入**。自动接续不是姿态混合。

事件另外存于按动作名组织的列表，包含事件时间和游标；循环回卷时处理旧周期尾部和新周期头部。没有完整业务调用图，不能推定伤害或战斗逻辑全部依赖这些 BAT 事件。

目标每次更新对各 Renderer 做 GetPropertyBlock→SetVector→SetPropertyBlock。TopHeroes 目前已能用 GPU 共享时钟推进行号，常态动画不必退回周期性逐对象写 MPB。

## 6. 屏幕外停什么

有效代码路径：

    VisibleController 设置不可见
      -> AvatarRig.ControllerVisible=false
      -> AvatarRig.enabled=false
      -> OnDisable 从 Updater 移除
      -> 停止该组件的时间、事件、挂点更新

OnEnable 重新加入：

- ReplayInEnable=true：时间清零；否则保留暂停前时间。
- ForcePoseOnEnable 可立即更新姿态。
- 还会调用启用回调；业务回调可能另选动作，不能保证所有对象都只续播。

VisibleController 的 OnBecameVisible/Invisible 调用 SetVisible；须自身 enabled 且 GameSettingData.EnableVisibleController=true 才传播到目标。本次全局设置为 true。未做镜头移出/移入行为实验，以上来自代码与配置，不能说已验证所有 Prefab 的目标绑定。

**另有分批视锥管理器：**

VisibleControllerMgr 每帧队列选取：

    K=min(队列长度, max(15, floor(登记数量*0.033333335)))

有效元素移队尾，无效元素移除；CalculateFrustumPlanes/TestPlanesAABB 后按变化更新状态，还有 IsOpen 开关。

但该管理器本次类型槽仍未初始化，没取得有效实例和 IsOpen 值。**只能作为包内可参考实现，不能计入当前场景已启用的优化。**

TopHeroes 建议屏幕外跳过展示姿态、挂点、参数提交；逻辑时间与战斗事件是否继续由游戏规则决定。GPU 全局时钟下要冻结续播，须记录暂停相位并在恢复时重置锚点；仅停止 C# Update 不会冻结 Shader 时钟。

## 7. CPU 挂点与 GPU 完整骨架分开

**冰龟有独立小型 CPU 挂点图，这是本次最值得借鉴的资源拆分。**

| 内容 | 尺寸 | 槽数 | 布局 |
| --- | --- | ---: | --- |
| GPU 动画区（由 UV 反推） | 117×315 | 39 | 每骨骼 3 texel，包含 B 行 |
| CPU 挂点纹理（原始数据验证） | 6×314 | 2 | 每挂点 3 texel，无 B 行 |

挂点名为 Bn_bone20、bone_root。CPU 实际 1884 个 half4=15072 字节，严格等于 6×314×8，约 14.72 KiB。GPU 推断载荷为 294840 字节，约 287.93 KiB。

节省的是为挂点保留的 CPU 数据，GPU 仍要完整动画。第一份配置仍为 48×436，并非所有对象都用了小图。

CPU 动作区间：attack 0–46（47 样本）、die 47–120（74）、idle 121–313（193）。

Clip.bind：

- 0：CPU 直接使用当前 Clip 的 xOffset/yOffset/yLength。
- 大于 0：使用 Config.offsets[bind−1] 的 CPU 专用区间。
- 不是顶点骨骼索引，也不是当前 Bindpose 行号。

CPU 采样：

    uv=(cpuOffset.x, cpuOffset.y+normalized*cpuOffset.z)
    x=RoundToInt(uv.x*CPUWidth-0.5)
    y=RoundToInt(uv.y*CPUHeight-0.5)
    address=y*CPUWidth+x+attachmentIndex*3

半整数为就近取偶。**CPU 取最近行，没有两帧插值。** 即使 GPU Linear，挂点仍可能与网格有小幅姿态差。

非 Job 每挂点 3 次 GetPixel，恢复：

    localPosition=(row0.w,row1.w,row2.w)
    forward=(row0.z,row1.z,row2.z)
    up=(row0.y,row1.y,row2.y)
    localRotation=LookRotation(forward,up)
    localScale=三个矩阵列向量长度

Job 读 half4 原始数组，同样取平移、方向、列长度，旋转使用 LookRotation 类似的 Mathematics 辅助函数。负缩放、剪切、退化方向不能假定等于完整 Transform 分解，自己的烘焙器应约束或验证。

每组更新：Complete 上次任务并释放 offsets → 分配 TempJob NativeArray<int> → 填索引 → GetRawTextureData<half4>() → Schedule IJobParallelForTransform。

这是 **CPU 可读纹理数据+Job**，不是 GPU Readback，也不是顶点 Compute 蒙皮。使用期间不能释放纹理 CPU 副本。2 个挂点不一定值得 Job 化；建议复用索引缓冲，并按实际挂点量选择主线程或 Job。

## 8. 实例化的直接证据

| 抓帧/Event | 索引数 | 实例数 | 骨骼图 | 唯一引用顶点权重分布 | 不同动画行 |
| --- | ---: | ---: | --- | --- | ---: |
| 满配 E159 | 1578 | 1 | 24×81 | 单550/双109/三8 | 1 |
| 满配 E173 | 3201 | 9 | 105×411 | 单1022/双79 | 9 |
| 低配行军 E2676 | 4134 | 44 | 78×339 | 单1105/双246 | 19 |

E2676 证明一张骨骼图、一个 draw 可以包含 44 实例及多个相位。部分参数相同，不能进一步认定业务按小队共享时钟。

代表 Shader 对象矩阵数组、动画参数数组容量均为 128，每实例包含对象变换相关矩阵与一个 _Offset float4。**128 是这份编译变体的容量，不是全游戏批次策略或 Unity 全平台上限。**

复刻需同 Mesh/submesh、材质/Shader 变体、纹理绑定；对象差异用实例属性传入。new Material、非实例化属性、不同渲染状态可能拆批。MPB 不天然保证合批，须验证实际 draw/实例数。

## 9. 三份抓帧的资源量

仅统计扫描条件命中的 BAT 候选绘制，以及这些绘制引用的去重 RGBA16F 骨骼图：

| 抓帧 | 全帧Draw | 全帧Dispatch | BAT候选Draw | 去重骨骼图 | 图数据载荷 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 满配 | 1591 | 0 | 28 | 17 | 4.896 MiB |
| 低配大世界行军 | 1016 | 0 | 21 | 12 | 3.639 MiB |
| 低配大世界1 | 2305 | 0 | 46 | 15 | 4.476 MiB |

载荷按 ΣW×H×8 计算，不含驱动对齐、CPU 可读副本、Mesh、颜色图和未使用资源。0 Dispatch 只适用于这些捕获。

    GPU 字节≈24*骨骼数*(B行数+各动作样本数之和)
    CPU 挂点字节≈24*挂点数*各动作样本数之和

预乘 BG 通常能去掉独立 B 行，但不同 Bindpose 模型须分别存各自 G×B。若骨骼顺序、坐标约定、动作一致而 B 不同，拆分 B/G 可以共享 G。当前两配置没有直接证明多个不同 B 正在共用一个 G，只证明格式支持按名字选择 B 区间。

## 10. 复刻时的美术与程序流程

**美术/烘焙：**

1. 保留 FBX/AnimationClip 源资产，指定骨骼顺序、动作集合、必需挂点。
2. 固定坐标系，获取 B；在独立对象采样 G。每个动作恢复初始姿态或正确求值，防止上一动作未写曲线污染下一动作。
3. 输出 GPU 纹理与动作区间，选择 B/G 或预乘 BG。双权重在导出时取最大两项并归一化。
4. 挂点另外烘焙小型 CPU 数据，仅保留必要 Transform。
5. 计算覆盖动作的 Bounds；约定根运动属于 Mesh 动画还是游戏对象移动。
6. 生成 MeshRenderer Prefab、共享材质、配置，源 Animator 不进入常态播放链；源素材供后续重烘。
7. 检查首末帧、循环、事件、挂点、缩放、阴影、常开描边。

第2/5/6项是复刻工程建议，不是已恢复目标 Editor 源码的声明。

**程序：**

- 轻量 Play/Stop/Speed/NormalizedTime 接口，提前映射动作名。
- 统一活跃集合；事件回调增删采用安全的延后机制。
- 区分展示暂停与业务暂停，不能因屏幕外丢伤害事件。
- 共享材质和纹理，上传实例参数，量实际合批情况。
- 必要挂点才更新，复用 NativeArray；换图/销毁/回收前完成任务。
- 资源引用与 NativeArray 视图生命周期统一管理。
- 相同场景/画质/分辨率/热状态下做真机对比，分别量主线程、渲染线程、GPU。

## 11. TopHeroes 的取舍

**保留预乘 BG。** 目标每有效骨骼读6次，当前普通单姿态路径读3次。拆分能帮助不同 B 模型共用 G，但不代表更快。

离线用 E159/E173/E2676 实际 half 矩阵、网格、实例参数验证：

    lerp(G0,G1,t)*B = lerp(G0*B,G1*B,t)

最大局部位置算术差约 4.44e−16（Python双精度）。采用理想 texel 中心，不含预乘结果再次写 half 的量化，**不是 GPU 像素一致性或精度零损失保证**。

**保留 GPU 共享时钟。** 目标由 CPU 算行并周期写 MPB；当前方案已能减少这部分提交，切动作/变速/暂停恢复时更新锚点即可。

**借鉴小型 CPU 挂点数据。** 冰龟是直接证据，避免为几个挂点让所有角色常驻完整 CPU 骨骼图。

**优先屏幕外减负。** 没远景就不必强加距离 LOD，先做好剔除、展示更新和业务时间语义。

**双权重在烘焙端完成。** 目标支持4项，但两笔多实例样本只有1/2权重；处理零权重、归一化与必要异常资产。

**不照抄分配与重复提交。** 目标每挂点组每次分配 offsets、每 Renderer Get/SetPropertyBlock 都还能改进，少量挂点 Job 未必划算。

**描边常开继续保留。** 目标位置专用 VS 不足以支持删掉当前法线和描边 Pass。GPU 总成本须含正文、描边、阴影、像素着色。

以上没有未测先报的 FPS 收益。

## 12. 尚不能从当前材料确认

- 原 Editor 的采样终点、采样率选择、骨骼整理与图集打包算法。
- 所有角色、画质、战斗场景是否走同一变体。
- 多实例批次的完整 Unity 原生提交栈。
- 多个不同 B 实际共享 G 的资源案例。
- 业务/Lua 对动作、事件、对象池、根运动的全部决策。
- 骁龙450同场景真实 CPU/GPU 收益。

核心格式、运行时公式、播放/可见性路径、独立挂点与实例化绘制已有足够证据建立同类实现。无需恢复整个游戏 C#，按数据契约写自己的烘焙器与控制器，再对统一测试动作验证即可。

**证据定位：**

- [配置与当前参数](evidence/avatar-runtime-snapshot.json)
- [CPU挂点组](evidence/runtime-bone-groups.json)
- [开关与补丁检查](evidence/runtime-update-settings.json)
- [三帧扫描](evidence/capture-scan.json)
- [离线验证](evidence/offline-validation.json)
- [ARM64方法索引](evidence/method-index.json)

原始大文件留在 TopHeroes 的 Library/ReverseEngineering/WJDR_1_16_12；此目录仅复制相关小型证据，不含整个 APK 或进程内存。
