## Add tap gesture at custom cell willreused in custom(again!) dynamic tableView

### 처음 시도했던 방법
- (너무나 의심없이)
- main.storyboard로 가서, prototype cell에 tap gesture를 드래그해서 끌어다놓는다.
- main.storyboard에서 identifier 설정된 segue를 만든다.
- main.storyboard에서 tap gesture를 찾아 automatic viewcontroller 영역에 드래그 해, IBAction을 만든다.
```objectc
- (IBAction)showTipDetail:(id)sender {
    [self performSegueWithIdentifier:@"showTipDetail" sender:sender];
}
```

- **waring이 뜬다!**

> 2015-11-25 16:06:24.484 NearHoneyTip[1250:48737] WARNING: A Gesture recognizer (<UITapGestureRecognizer: 0x7f9553d21f10; state = Possible; view = <UITableViewCell 0x7f9553fb26e0>; target= <(action=showTipDetail:, target=<NHTMainTableViewController 0x7f9553d22a50>)>>) was setup in a storyboard/xib to be added to more than one view (-><UITableViewCell: 0x7f9553e69810; frame = (0 0; 320 160); clipsToBounds = YES; gestureRecognizers = <NSArray: 0x7f9553e73540>; layer = <CALayer: 0x7f9553e69be0>>) at a time, this was never allowed, and is now enforced. Beginning with iOS 9.0 it will be put in the first view it is loaded into.

### 경고 구글링 결과

- swift코드가 많이 나온다. 전 아직 object-c인데요....;;
- 그냥 애플이 강제한다고 한다.

> We can no longer add a single Gesture Recognizer to multiple views. Apple is now enforcing that rule. The Gesture Recognizer will now only be applied to the first view it finds, That's why your scrollviews fail to respond to gestures. [original](http://forum.cocos2d-objc.org/t/catastrophic-crash-involving-gesture-recognizer/17614/6)

- 나도 왜 그러는지 알고 싶다.

> Does the team intend to publish a swifty solution more adapted to iOS9 ? [original](http://www.appcoda.com/swipeable-uitableviewcell-tutorial/)

### 방법2: 코드

- cell의 프로퍼티인 gestureRecognizers에 tapGestureRecognizers를 그냥 추가하면 된다.
- 그 전에 UITapGestureRecognizer instance 하나 만들고.

```objectc
  UITapGestureRecognizer *tapCellForTipDetail = [[UITapGestureRecognizer alloc] initWithTarget: self action: @selector(didTapCell:)];
    
  cell.gestureRecognizers = [[NSArray alloc] initWithObjects:tapCellForTipDetail, nil];
```
- UITapGestureRecognizer action을 위해 didTapCell하나 추가했다.

```objectc
- (void) didTapCell:(UITapGestureRecognizer *) recognizer{
    [self showTipDetail:recognizer];
}
```
- 끝 :)
- 참고 코드 : [original](http://stackoverflow.com/questions/32288082/ios-how-to-write-handler-for-tap-gesture-recognizer-if-dragged-in-from-storyboa)

#### 더 읽어볼거리
- UIGestureRecognizer : target, action에 대해 알 수 있음  [click](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIGestureRecognizer_Class/)
- UIView : view and gesture recognizers [click](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIView_Class/#//apple_ref/doc/uid/TP40006816-CH3-SW104)
- Gesture Recognizer : event handle 개념을 알 수 있음[click](https://developer.apple.com/library/tvos/documentation/EventHandling/Conceptual/EventHandlingiPhoneOS/GestureRecognizer_basics/GestureRecognizer_basics.html#//apple_ref/doc/uid/TP40009541-CH2-SW44)
- 처음에 문제인 줄 알았던 segue : [click](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/UsingSegues.html#//apple_ref/doc/uid/TP40007457-CH15-SW1)
- swift도 이런 문제가 있나보다... : 스위프트는 코드 이렇게 써봐야지 [click](http://stackoverflow.com/questions/33065686/ios-9-gesture-recognizer-was-setup-in-a-storyboard-xib-to-be-added-to-more-than)