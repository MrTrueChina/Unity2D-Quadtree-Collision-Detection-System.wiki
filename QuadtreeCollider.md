## IsCollitionToCollider
### public bool IsCollitionToCollider([QuadtreeCollider](https://github.com/MrTrueChina/Unity2D-Quadtree-Collision-Detection-System/wiki/QuadtreeCollider) collider)
如果这个碰撞器与指定碰撞器发生碰撞，返回true，否则返回false  

## SubscribeCollisionEnter
### public void SubscribeCollisionEnter([IOnQuadtreeCollisionEnter](https://github.com/MrTrueChina/Unity2D-Quadtree-Collision-Detection-System/wiki/IOnQuadtreeCollisionEnter) subscriber)
订阅这个碰撞器的碰撞器进入事件  

## CancelSubscribeCollisionEnter
### public void CancelSubscribeCollisionEnter([IOnQuadtreeCollisionEnter](https://github.com/MrTrueChina/Unity2D-Quadtree-Collision-Detection-System/wiki/IOnQuadtreeCollisionEnter) subscriber)
取消订阅这个碰撞器的碰撞器进入事件  

## SubscribeCollisionStay
### public void SubscribeCollisionStay([IOnQuadtreeCollisionStay](https://github.com/MrTrueChina/Unity2D-Quadtree-Collision-Detection-System/wiki/IOnQuadtreeCollisionStay) subscriber)
订阅这个碰撞器的碰撞器停留事件  

## CancelSubscribeCollisionStay
### public void CancelSubscribeCollisionStay([IOnQuadtreeCollisionStay](https://github.com/MrTrueChina/Unity2D-Quadtree-Collision-Detection-System/wiki/IOnQuadtreeCollisionStay) subscriber)
取消订阅这个碰撞器的碰撞器停留事件  

## SubscribeCollisionExit
### public void SubscribeCollisionExit([IOnQuadtreeCollisionExit](https://github.com/MrTrueChina/Unity2D-Quadtree-Collision-Detection-System/wiki/IOnQuadtreeCollisionExit) subscriber)
订阅这个碰撞器的碰撞器离开事件  

## CancelSubscribeCollisionExit
### public void CancelSubscribeCollisionExit([IOnQuadtreeCollisionExit](https://github.com/MrTrueChina/Unity2D-Quadtree-Collision-Detection-System/wiki/IOnQuadtreeCollisionExit) subscriber)
取消订阅这个碰撞器的碰撞器离开事件  