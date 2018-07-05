# 性能
性能优化主要围绕CPU、GPU和内存三个方面进行，对于特定的应用，首先应当定位当前的性能瓶颈，在此基础上再进行优化。
## CPU
主要可以分为引擎模块性能开销和自身代码性能开销，其中引擎模块又可以分为渲染模块、动画模块、UI模块、粒子系统、物理模块、加载模块和GC调用等。
### 渲染模块
主要是降低DrawCall(利用unity的动态合批和静态合批，减少材质种类，合并贴图等)、简化资源(监测每帧的三角形面数，顶点数，网格资源，文理资源的使用等)、Lod、Occlusion culling和Culling Distance等等。
### UI模块
动态元素和静态元素进行分离，放在不同的画板中(如NGUI中的UIPanel，动态元素变化后，是以一个UIPanel为单位进行重建的)，按频率将动态元素放在同一个画板中，并控制同一个画板中动态元素的数量。
### 加载模块
卸载(场景卸载后，引擎会Destroy掉未标识为DontDestroyOnLoad的GameObject和Component,此时的性能开销主要取决于OnDestroy中的逻辑代码，另外，Resource.UnloadUnusedAssets的调用通常消耗较大，主要取决于当前场景中Asset和Object的数量。)
## GPU
## 内存