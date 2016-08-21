# Show
![section_headers](https://github.com/AllenCoder/BaseRecyclerViewAdapterHelper/blob/master/demo_res/section_headers.gif)

# Getting started

 1. Entity must inherit ***SectionEntity***




``` java
public class MySection extends SectionEntity<Video> {
    private boolean isMore;
    public MySection(boolean isHeader, String header) {
        super(isHeader, header);
    }

    public MySection(Video t) {
        super(t);
    }
}
```


2. adapter construct requires two different layout id, first is the item layout, the second is the head ,the item data loading on ***convert***, the head data will be load ***convertHead*** method


``` java
public class SectionAdapter extends BaseSectionQuickAdapter<MySection> {
     public SectionAdapter(int layoutResId, int sectionHeadResId, List data) {
        super(layoutResId, sectionHeadResId, data);
    }
    @Override
    protected void convert(BaseViewHolder helper, MySection item) {
        helper.setImageUrl(R.id.iv, (String) item.t);
    }
    @Override
    protected void convertHead(BaseViewHolder helper,final MySection item) {
        helper.setText(R.id.header, item.header);

        helper.setOnClickListener(R.id.more, new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                Toast.makeText(context,item.header+"more..",Toast.LENGTH_LONG).show();
            }
        });
    }

```

# Show
![load_more](https://github.com/AllenCoder/BaseRecyclerViewAdapterHelper/blob/master/demo_res/load_more.gif)

# Getting started
Register RequestLoadMoreListener ，the sliding back when the last call onLoadMoreRequested Item method.
``` java
mQuickAdapter.setOnLoadMoreListener(new BaseQuickAdapter.RequestLoadMoreListener() {
            @Override
            public void onLoadMoreRequested() {
                // to update data
                mRecyclerView.post(new Runnable() {
                    @Override
                    public void run() {
                        if (mCurrentCounter >= TOTAL_COUNTER) {
                            // loadComplete
                           mQuickAdapter.loadComplete();
                        } else {
                            // addData
                            mQuickAdapter.addData(DataServer.getSampleData(PAGE_SIZE));
                            mCurrentCounter = mQuickAdapter.getData().size();
                        }
                    }

                });
            }
        });
```

## Set custom loading layout 

``` java
mQuickAdapter.setLoadingView(customView);
```

## Add  exception tips
Call fails to load showLoadMoreFailedView () failed to load footer can be displayed, and click on the footer will reload.
``` java
mQuickAdapter.showLoadMoreFailedView();
```
## Custom exception tips
If you want to customize the load failed footer, needs showLoadMoreFailedView () call setLoadMoewFailedView (customView) before passing defined View.
``` java
mQuickAdapter.setLoadMoewFailedView(customView);
```
[**Join us**](https://github.com/CymChad/BaseRecyclerViewAdapterHelper/wiki/%E5%8A%A0%E5%85%A5%E6%88%91%E4%BB%AC)





