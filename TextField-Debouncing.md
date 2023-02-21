# TextField Debouncing

## 문제
- 실시간 번역을 위해 TextField가 onChange되는 상황마다 번역 쿼리를 날리도록 구현했다.
- 하지만 타자가 너무 빠르거나 문장이 길어질때 **번역 결과가 굉장히 느리게 출력**되는 문제가 발생했다..

## 해결책
- 우연히 친구에게 TextField Debouncing을 듣게 되어 Combine을 사용하여 해결

## 코드
```
$text
    .debounce(for: .seconds(0.1), scheduler: DispatchQueue.main)
    .sink(receiveValue: { [weak self] t in
        self?.debouncedText = t
     })
```
의외로 해결책은 간단했다.  
ViewModel 내 받아오는 text를 Combine 내 debounce를 이용해 매 0.1초마다 텍스트를 받아 쿼리를 날려줬고,  
그 결과 번역 출력 속도가 압도적으로 향상되었다.
