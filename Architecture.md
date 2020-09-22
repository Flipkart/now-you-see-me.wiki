Each view decides whether it should be tracked and can set different viewability conditions to listen to.

There is a single API exposed to track any view. So when you call [```trackView()```](https://flipkart.github.io/now-you-see-me/Extensions/UIView.html#/s:So6UIViewC11NowYouSeeMeE9trackView_10conditionsyAC19ViewabilityListener_pSg_SayAC0G9Condition_pGtF) from any view, a ```ViewTracker``` is attached to the view which keeps a track of the current viewability percentage of the view

Whenever there is a change in viewability percentage, the ```ViewTracker``` asks all the [```ViewConditions```](https://flipkart.github.io/now-you-see-me/Protocols/ViewCondition.html) attached to the view to [```evaluate()```](https://flipkart.github.io/now-you-see-me/Protocols/ViewCondition.html#/s:11NowYouSeeMe13ViewConditionP8evaluate3for14viewPercentageyAA11ScrollStateO_SftF) themselves.

<br/>

![Architecture](https://raw.githubusercontent.com/Flipkart/now-you-see-me/master/Assets/Architecture.png)

<br/>

The view tracker creates a graph structure of all the trackable views and uses it to update the viewability of children when there is a change in the parent.

To calculate and update the percentage viewability of a view, the ```ViewTracker``` relies on *KVO* on its frame and the contentOffset of the parent scroll view.

The tracker also gets notified by some *swizzled* lifecycle events of UIView and UIViewController to effectively manage and update the viewability percentage.
