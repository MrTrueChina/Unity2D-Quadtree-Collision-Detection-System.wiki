**由于U3D没有提供组件挂载和移除事件，本系统基于事件委托进行使用，为简化使用提供了自动订阅功能，因此有两种使用方法：**  

## 使用自动订阅
1.将[本系统的碰撞器器](https://github.com/MrTrueChina/Unity2D-Quadtree-Collision-Detection-System/wiki/Colliders)挂载到需要检测碰撞的物体上  
2.在需要进行检测的物体的碰撞器组件上勾选 IsDetector  
3.在需要接收事件的脚本中根据需要实现[接收事件的接口](https://github.com/MrTrueChina/Unity2D-Quadtree-Collision-Detection-System/wiki/API#%E6%8E%A5%E5%8F%A3)  

**警告**：自动订阅的原理是在 Awake 时查询物体上所有组件并将实现了接口的组件的方法进行**唯一一次订阅**，这个订阅**不会被取消**。因此自动订阅只适用于需要碰撞检测的组件在物体**实例化时就已经存在**的情况（**可以启用和禁用**），如果**组件在实例化后才挂载会无法订阅**。虽然订阅不会取消，但由于使用了 UnityEvent 如果组件中途销毁并不会导致内存泄漏。

## 手动订阅
1.将[本系统的碰撞器](https://github.com/MrTrueChina/Unity2D-Quadtree-Collision-Detection-System/wiki/Colliders)挂载到需要检测碰撞的物体上  
2.取消勾选 Auto Subscribe  
3.在需要进行检测的物体的碰撞器组件上勾选 IsDetector  
4.根据逻辑在需要的位置使用碰撞器的[订阅和取消订阅方法](https://github.com/MrTrueChina/Unity2D-Quadtree-Collision-Detection-System/wiki/QuadtreeCollider)来订阅和取消订阅碰撞器组件的三个事件中的一个或多个  

**建议**：虽然手动订阅并不需要像自动订阅一样实现[接收事件的接口](https://github.com/MrTrueChina/Unity2D-Quadtree-Collision-Detection-System/wiki/API#%E6%8E%A5%E5%8F%A3)，但依然建议实现这些接口以保证代码一致性。

## 修改配置
通过 Tools -> Quadtree -> Quadtree Config 的配置窗口可以根据需要调整四叉树参数进行优化。