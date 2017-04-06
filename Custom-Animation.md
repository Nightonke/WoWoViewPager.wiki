If the existed animations can not meet the demand, then you can custom your own animations. For all animations, they must extends from [PageAnimation](https://github.com/Nightonke/WoWoViewPager/blob/master/wowoviewpager/src/main/java/com/nightonke/wowoviewpager/Animation/PageAnimation.java) or its abstract sub-classes.

<img src="https://github.com/Nightonke/WoWoViewPager/blob/master/Pictures/PageAnimations.png" width=600>

As the picture shows, you can try to extends:
- PageAnimation
- [SingleColorPageAnimation](https://github.com/Nightonke/WoWoViewPager/blob/master/wowoviewpager/src/main/java/com/nightonke/wowoviewpager/Animation/SingleColorPageAnimation.java), which aims to change a single color.
- [MultiColorPageAnimation](https://github.com/Nightonke/WoWoViewPager/blob/master/wowoviewpager/src/main/java/com/nightonke/wowoviewpager/Animation/MultiColorPageAnimation.java), which is used to change multi-color.
- [TextPageAnimation](https://github.com/Nightonke/WoWoViewPager/blob/master/wowoviewpager/src/main/java/com/nightonke/wowoviewpager/Animation/TextPageAnimation.java), performs a text-transformation animation.
- [XYPageAnimation](https://github.com/Nightonke/WoWoViewPager/blob/master/wowoviewpager/src/main/java/com/nightonke/wowoviewpager/Animation/XYPageAnimation.java), changes x and y values of position, translation, scale or anything else.
- [XYZPageAnimation](https://github.com/Nightonke/WoWoViewPager/blob/master/wowoviewpager/src/main/java/com/nightonke/wowoviewpager/Animation/XYZPageAnimation.java), provides an animation to change x, y and z values of 3D position, rotation or anything else.