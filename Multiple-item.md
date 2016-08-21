## Show
![Use it custom item view type](https://github.com/AllenCoder/BaseRecyclerViewAdapterHelper/blob/master/demo_res/multiple_item.gif)

## Getting started
 1. Entity must inherit ***MultiItemEntity*** 
 

``` java
public class MultipleItem implements MultiItemEntity {
    public static final int TEXT = 1;
    public static final int IMG = 2;
    private int itemType;


    public MultipleItem(int itemType, String content) {
        this.itemType = itemType;
    }

    public MultipleItem(int itemType) {
        this.itemType = itemType;
    }

    @Override
    public int getItemType() {
        return itemType;
    }
}

```
2. binding itemType with layout

``` java
public class MultipleItemQuickAdapter extends BaseMultiItemQuickAdapter<MultipleItem> {

    public MultipleItemQuickAdapter(List data) {
        super(data);
        addItemType(MultipleItem.TEXT, R.layout.text_view);
        addItemType(MultipleItem.IMG, R.layout.image_view);
    }

    @Override
    protected void convert(BaseViewHolder helper, MultipleItem item) {
        switch (helper.getItemViewType()) {
            case MultipleItem.TEXT:
                helper.setImageUrl(R.id.tv, item.getContent());
                break;
            case MultipleItem.IMG:
                helper.setImageUrl(R.id.iv, item.getContent());
                break;
        }
    }

}
```
[**Join us**](https://github.com/CymChad/BaseRecyclerViewAdapterHelper/wiki/%E5%8A%A0%E5%85%A5%E6%88%91%E4%BB%AC) 


