To introduce how to use WoWoViewPager, I will take scale animation as an example. Typically, 3 steps are need to create animations with WoWoViewPager. Check the [activity class file](https://github.com/Nightonke/WoWoViewPager/blob/master/app/src/main/java/com/nightonke/wowoviewpagerexample/WoWoScaleAnimationActivity.java) for more details.

### Add WoWoViewPager
Add WoWoViewPager in the .xml file of the activity.
```
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:layout_gravity="center"
    tools:context="com.nightonke.wowoviewpagerexample.WoWoScaleAnimationActivity">

    <com.nightonke.wowoviewpager.WoWoViewPager
        android:id="@+id/wowo_viewpager"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        />

    <!--The view that need to play a scale animation-->
    <View
        android:id="@+id/test"
        android:layout_width="80dp"
        android:layout_height="80dp"
        android:layout_centerInParent="true"
        android:background="@drawable/background_scale"
        />

    ...

</RelativeLayout>
```

### Adapter
Set the adapter of WoWoViewPager. For convenience, you can use [WoWoViewPagerAdapter](https://github.com/Nightonke/WoWoViewPager/blob/master/wowoviewpager/src/main/java/com/nightonke/wowoviewpager/WoWoViewPagerAdapter.java) to do that job.
```
wowo = (WoWoViewPager)findViewById(R.id.wowo_viewpager);
wowo.setAdapter(WoWoViewPagerAdapter.builder()
        .fragmentManager(getSupportFragmentManager())
        .count(fragmentNumber())                       // Fragment Count
        .colorsRes(fragmentColorsRes())                // Colors of fragments, with transparent as default
        .build());
```
And of course, you can use your own adapter for WoWoViewPager if needed. The adapter does not influence the animations but just contents of fragments. If you wanna know why, check the [principle of WoWoViewPager]()

### Animations

