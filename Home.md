**숫자 a, b가 주어졌을 때 a를 b로 나눈 몫과 나머지를 공백으로 구분해 출력해보세요!**


input example:<br>
`5 3`<br><br>
output example:<br>
`1 2`<br><br><br>
이런 상황에서 파이썬에 익숙치가 않다면 아래처럼 나머지와 몫을 따로 구할거라고 예상이 돼요.<br>
`print(a//b, a%b)`<br>
이런 방식으로 말이죠.<br><br><br><br><br>
파이썬에서는 간단합니다!<br>
div와 unpacking을 이용한다면 다음과 같이 작성할 수 있어요.<br>
`print( *divmmod(a,b) )`<br><br>
output:<br>
`1 2`<br><br><br>
div: 몫과 나머지를 한 번에 구하는 함수<br>
unpacking(*): 한 번에 묶여있던 인자들을 개별 인자로 분리<br><br>
만약 *(unpacking)을 붙이지 않는다면 결과는 아래와 같아져요.<br>
`(1, 2)`<br><br><br>