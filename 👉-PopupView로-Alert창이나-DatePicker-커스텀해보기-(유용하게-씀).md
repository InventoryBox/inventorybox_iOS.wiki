<img src="https://user-images.githubusercontent.com/56102421/87782071-cd068080-c86c-11ea-939a-89795eee34b9.png" width="30%">  <img src="https://user-images.githubusercontent.com/56102421/87782073-ce37ad80-c86c-11ea-8118-0252346ce433.png" width="30%">  

1. VC를 하나 만들고 backgroundColor -> Clear Color 
2. 밑에 UIVIew 하나를 만들고 그 위에 원하는 뷰로 커스텀하기
3. 자연스럽게 백그라운드 뷰가 어두워지게 하는 모션을 위하여 이동전 View에 backgroundPopupView하나를 깔고 alpha를 0으로 주기

이동 전 VC내 코드

```swift
// VC에서 어두워지게 하는 backgroundView 만들기
private func setPopupBackgroundView() {
        
        popupBackgroundView.isHidden = true
        popupBackgroundView.alpha = 0
        self.view.bringSubviewToFront(popupBackgroundView)
        NotificationCenter.default.addObserver(self, selector: #selector(didDisappearPopup), name: .init("popup"), object: nil)
}
// popupBackgroundView 어두워지는 애니메이션
func animatePopupBackground(_ direction: Bool) {
        
        let duration: TimeInterval = direction ? 0.35 : 0.15
        let alpha: CGFloat = direction ? 0.54 : 0.0
        self.popupBackgroundView.isHidden = !direction
        UIView.animate(withDuration: duration) {
            self.popupBackgroundView.alpha = alpha
        }
}
// 다시 VC로 돌아올 때 popupBackgroundView 애니메이션으로 지워주기
@objc func didDisappearPopup(_ notification: Notification) {
        animatePopupBackground(false)
}
// 메모리를 차지하므로 항상 옵저버 지워주기
deinit {
        NotificationCenter.default.removeObserver(self)
}
```

> 노티를 통해 다시 원래 VC로 돌아왔다는 것을 알리고, 어둡게 하는 backgroundView를 숨겨줌
>
> 또한, 노티를 통해 원하는 데이터를 주고받을 수 있음

이동 후 팝업 VC 내 코드

```swift
@IBAction func dismissPopup(_ sender: Any) {
  
        NotificationCenter.default.post(name: .init("popup"), object: nil, userInfo: ["??": ??])      
        self.dismiss(animated: true)
}
```

> 노티를 통해 알려줌
