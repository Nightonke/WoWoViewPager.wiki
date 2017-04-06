![](https://github.com/Nightonke/WoWoViewPager/blob/master/Pictures/WoWoShapeColorAnimation.gif)

Similar to [WoWoShapeColorAnimation](https://github.com/Nightonke/WoWoViewPager/blob/master/wowoviewpager/src/main/java/com/nightonke/wowoviewpager/Animation/WoWoShapeColorAnimation.java), [WoWoStateListColorAnimation](https://github.com/Nightonke/WoWoViewPager/blob/master/wowoviewpager/src/main/java/com/nightonke/wowoviewpager/Animation/WoWoStateListColorAnimation.java) changes the background drawable color of a view. Notice that the drawable must be `StateListDrawable`, which means the resource file of the drawable should look like:
```
<?xml version="1.0" encoding="utf-8"?>
<selector xmlns:android="http://schemas.android.com/apk/res/android" >
    <item android:state_pressed="true" >
        <shape android:shape="oval"  >
            <solid android:color="@color/red" />
        </shape>
    </item>

    <item >
        <shape android:shape="oval"  >
            <solid android:color="@color/blue_4"/>
        </shape>
    </item>
</selector>
```
Then in [activity](https://github.com/Nightonke/WoWoViewPager/blob/master/app/src/main/java/com/nightonke/wowoviewpagerexample/WoWoStateListColorAnimationActivity.java) file:
```
@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    addAnimations(findViewById(R.id.test1), Chameleon.RGB);
    addAnimations(findViewById(R.id.test2), Chameleon.HSV);
}

private void addAnimations(View view, Chameleon chameleon) {
    ViewAnimation viewAnimation = new ViewAnimation(view);
    viewAnimation.add(WoWoStateListColorAnimation.builder().page(0)
            .from("#ff0000", "#ffff00").to("#ffff00", "#00ff00").chameleon(chameleon).build());
    viewAnimation.add(WoWoStateListColorAnimation.builder().page(1)
            .from("#ffff00", "#00ff00").to("#000000", "#0000ff").chameleon(chameleon).build());
    viewAnimation.add(WoWoStateListColorAnimation.builder().page(2)
            .from("#000000", "#0000ff").to("#ff0000", "#ffff00").chameleon(chameleon).build());
    viewAnimation.add(WoWoStateListColorAnimation.builder().page(3).start(0).end(0.5)
            .from("#ff0000", "#ffff00").to("#000000", "#0000ff").chameleon(chameleon).build());
    viewAnimation.add(WoWoStateListColorAnimation.builder().page(3).start(0.5).end(1)
            .from("#000000", "#0000ff").to("#ff0000", "#ffff00").chameleon(chameleon).build());
    wowo.addAnimation(viewAnimation);
    wowo.setEase(ease);
    wowo.setUseSameEaseBack(useSameEaseTypeBack);
    wowo.ready();
}
```
As mentioned in [TextView TextColor Animation](https://github.com/Nightonke/WoWoViewPager/wiki/TextView-TextColor-Animation), every animation that extends from [SingleColorPageAnimation](https://github.com/Nightonke/WoWoViewPager/blob/master/wowoviewpager/src/main/java/com/nightonke/wowoviewpager/Animation/SingleColorPageAnimation.java) and [MultiColorPageAnimation](https://github.com/Nightonke/WoWoViewPager/blob/master/wowoviewpager/src/main/java/com/nightonke/wowoviewpager/Animation/MultiColorPageAnimation.java) has a parameter named [`Chameleon`](https://github.com/Nightonke/WoWoViewPager/blob/master/wowoviewpager/src/main/java/com/nightonke/wowoviewpager/Enum/Chameleon.java) which performs the discoloration job. Check [Chameleon Wiki](https://github.com/Nightonke/WoWoViewPager/wiki/Chameleon) to know about the difference between `RGB` and `HSV` discoloration-styles and how they works.

WoWoStateListColorAnimation extends [MultiColorPageAnimation](https://github.com/Nightonke/WoWoViewPager/blob/master/wowoviewpager/src/main/java/com/nightonke/wowoviewpager/Animation/MultiColorPageAnimation.java) and [PageAnimation](https://github.com/Nightonke/WoWoViewPager/blob/master/wowoviewpager/src/main/java/com/nightonke/wowoviewpager/Animation/PageAnimation.java). Check more implementation details in its superclasses.

#### Methods List of WoWoStateListColorAnimation.builder()
<img src="https://github.com/Nightonke/WoWoViewPager/blob/master/Pictures/MultiColorPageAnimationBuilderMethods.png" width=400>