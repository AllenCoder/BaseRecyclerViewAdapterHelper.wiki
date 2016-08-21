# Use it add adaptar Animation

## Show
![animation](https://github.com/AllenCoder/BaseRecyclerViewAdapterHelper/blob/master/demo_res/animation.gif)

## How to use?
Just to openLoadAnimation (default ALPHAIN animation)
``` java
quickAdapter.openLoadAnimation();
```
we support 5 kind of animtation
```java
    /**
     * Use with {@link #openLoadAnimation}
     */
    public static final int ALPHAIN = 0x00000001;
    /**
     * Use with {@link #openLoadAnimation}
     */
    public static final int SCALEIN = 0x00000002;
    /**
     * Use with {@link #openLoadAnimation}
     */
    public static final int SLIDEIN_BOTTOM = 0x00000003;
    /**
     * Use with {@link #openLoadAnimation}
     */
    public static final int SLIDEIN_LEFT = 0x00000004;
    /**
     * Use with {@link #openLoadAnimation}
     */
    public static final int SLIDEIN_RIGHT = 0x00000005;
```

we also support custom animation
```java
quickAdapter.openLoadAnimation(new BaseAnimation() {
                            @Override
                            public Animator[] getAnimators(View view) {
                                return new Animator[]{
                                        ObjectAnimator.ofFloat(view, "scaleY", 1, 1.1f, 1),
                                        ObjectAnimator.ofFloat(view, "scaleX", 1, 1.1f, 1)
                                };
                            }
                        });
```
The default animation for each item only once, if you want to repeat the animation method can be called at

``` java
mQuickAdapter.isFirstOnly(false);
```
[Join us][1]


  [1]: https://github.com/AllenCoder/BaseRecyclerViewAdapterHelper/wiki