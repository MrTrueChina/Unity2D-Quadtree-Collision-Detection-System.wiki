# namespace MtC.Tools.Quadtree

## 接口

### IOnQuadtreeCollisionEnter
实现接口中的 OnQuadtreeCollisionEnter(QuadtreeCollider collider) 方法，当有碰撞器进入该碰撞器碰撞范围时该方法将被调用

### IOnQuadtreeCollisionStay
实现接口中的 OnQuadtreeCollisionStay(QuadtreeCollider collider) 方法，当有碰撞器停留在该碰撞器碰撞范围内时该方法将被调用

### IOnQuadtreeCollisionExit
实现接口中的 OnQuadtreeCollisionExit(QuadtreeCollider collider) 方法，当有碰撞器离开该碰撞器碰撞范围时该方法将被调用

## 类

### QuadtreeCollider

#### IsCollitionToCollider
public bool IsCollitionToCollider(QuadtreeCollider collider)
如果这个碰撞器与指定碰撞器发生碰撞，返回true，否则返回false