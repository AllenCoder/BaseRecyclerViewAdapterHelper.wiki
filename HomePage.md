# HomePage
----------------

![Paste_Image.png](https://github.com/CymChad/BaseRecyclerViewAdapterHelper/blob/develop/demo_res/logo.jpg)  

## How to use?

Add it in your root build.gradle at the end of repositories:

```groovy
allprojects {
	repositories {
		...
		maven { url "https://jitpack.io" }
	}
}
```

Add the dependency

```groovy
dependencies {
        compile 'com.github.CymChad:BaseRecyclerViewAdapterHelper:VERSION_CODE'
}

```
eg: VERSION_CODE =v1.9.8

```groovy
dependencies {
        compile 'com.github.CymChad:BaseRecyclerViewAdapterHelper: v1.9.8'
}

```

you can use this [**VERSION_CODE**](https://github.com/CymChad/BaseRecyclerViewAdapterHelper/releases)  to replace
> notice: **Both have to write**, or else can not be loaded successfully.

# What can it do ?

 - Optimization adapter to reduce code
 ` compare with original adapter ,we reduce 70% of the code 。`
  
 - Add item click and item chlid click
    - OnItemClickListener 
    - OnItemChildClickListener
    - OnItemLongClickListener
    - OnItemChildLongClickListener 

 - Use it add adaptar Animation
 - Use it add header and footer
 - Use it load more
 - Use it custom item view type
 - Use it setEmptyView
 - Use it drag and swipe item
 - Expandable Item
 
 >[**add us**](https://github.com/CymChad/BaseRecyclerViewAdapterHelper/wiki/%E5%8A%A0%E5%85%A5%E6%88%91%E4%BB%AC) |  [**common issue**](https://github.com/CymChad/BaseRecyclerViewAdapterHelper/wiki/%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98)

