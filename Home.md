## 부족했던 부분

> StringCalculator.java

```
result = Calculator.calculate(result, symbol, second);
```
반환값(result)를 선언하지 않아 Run이후 식을 입력하니 첫 번째로 입력한 수가 고정되어 고정된 수와 그 이후에 입력된 값에만 연산을 함
```
ex) 3 * 10 + 2 - 2 / 5
곱셈 : 30
덧셈 : 5
뺄셈 : 1
나눗셈 : 0
최종결과 : 0
```

