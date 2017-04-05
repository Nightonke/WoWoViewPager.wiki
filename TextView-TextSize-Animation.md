![](https://github.com/Nightonke/WoWoViewPager/blob/master/Pictures/WoWoTextViewTextSizeAnimation.gif)

[WoWoTextViewTextSizeAnimation](https://github.com/Nightonke/WoWoViewPager/blob/master/wowoviewpager/src/main/java/com/nightonke/wowoviewpager/Animation/WoWoTextViewTextSizeAnimation.java) changes the text size of a TextView instance. Any sub-class extends TextView is able to perform this animation.
```
@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    ViewAnimation viewAnimation = new ViewAnimation(findViewById(R.id.test));
    viewAnimation.add(WoWoTextViewTextSizeAnimation.builder().page(0)
            .fromSp(50).toSp(20).build());
    viewAnimation.add(WoWoTextViewTextSizeAnimation.builder().page(1)
            .fromSp(20).toSp(60).build());
    viewAnimation.add(WoWoTextViewTextSizeAnimation.builder().page(2)
            .fromSp(60).toSp(5).build());
    viewAnimation.add(WoWoTextViewTextSizeAnimation.builder().page(3).start(0).end(0.5)
            .fromSp(5).toSp(50).build());
    viewAnimation.add(WoWoTextViewTextSizeAnimation.builder().page(3).start(0.5).end(1)
            .fromSp(50).toSp(30).build());
    wowo.addAnimation(viewAnimation);
    wowo.setEase(ease);
    wowo.setUseSameEaseBack(useSameEaseTypeBack);
    wowo.ready();
```
What if I wanna change the text size of a custom view that's not extends from TextView? Check [Custom Animation](https://github.com/Nightonke/WoWoViewPager/wiki/Custom-Animation) for an answer.

WoWoTextViewTextSizeAnimation extends [PageAnimation](https://github.com/Nightonke/WoWoViewPager/blob/master/wowoviewpager/src/main/java/com/nightonke/wowoviewpager/Animation/PageAnimation.java). Check more implementation details in its superclass.

#### Methods List of WoWoTextViewTextSizeAnimation.builder()
<img src="https://github.com/Nightonke/WoWoViewPager/blob/master/Pictures/WoWoTextViewTextSizeAnimationBuilderMethods.png" width=400>