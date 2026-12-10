## 2026-12-10

```
#숫자와 문자 사이에 +연산을 쓸 수가 없어요
#문자+문자(o), 숫자+문자(x)
print("hello"+"world")
name="kim"
age=21
print("제 이름은"+name+"입니다. 저는"+str(age)+"살입니다.")

#endswith()
a="test.py"
print(a.endswith("py"))

#split()
a="1 2 3 4 5"
print(a.split(" "))
a="1/2/3/4/5"
print(a.split("/"))

#문자열 -> 문자 분해 리스트 저장
a="hello world!"
b=list(a)
print(b)

#join()
a=['apple','grape','banana']
#리스트 -> 요소 사이사이에 "-"넣고 싶다
print("-".join(a))
#문자열 -> 문자 문자 사이에 "/"넣고 싶다
b="python"
print("/".join(b))

#strip() 양쪽 공백(특수단어)제거
s="#####this is example$$###"
print(s.strip("#$")

#ord() 아스키코드표 문자 -> 10진수 (A->65, a->97)
print(ord('A'))

#chr() 아스키코드표 10진수->문자
print(chr(65))
```
