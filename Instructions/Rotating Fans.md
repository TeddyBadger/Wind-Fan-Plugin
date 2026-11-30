Due to how the wind is made, it gets it's direction value in the construction graph: so when the rotation is changed, the direction value does not change with it. To fix this problem, follow the guidance below that shows a method I used to rotate a fan in one axis between two points.

---

First of all, in the actor you are using to control the rotation, you need to create two variables to store the bounds of rotation. I also recommend using a boolean to control which direction it should rotate, but it depends on how you are wanting to use it. For me, I have a branch to check the direction and then another branch to make sure the rotation does not exceed the bounds.

![BranchesRotation.png](../Images/BranchesRotation.png)

---

After you have these, you can use your own method of rotating the fan's static mesh parts. For me, I used a long interaction method and had delta value which is the time spent interacting, and used this with a multiplier to add to the rotation values.

![ActorRotation.png](../Images/ActorRotation.png)

---

Unfortunately, the direction value is not linked to the rotation of the actor, so this is where the main part of the guidance is needed. You will need a timeline to control going between 0 and 1 for the axis rotation values, and using a lerp you can have the timeline updated output pin into changing the direction value smoothly.

![DirectionRotation.png](../Images/DirectionRotation.png)

---