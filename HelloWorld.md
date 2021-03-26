# Hello World

## 1. 사전준비
### 1-1. JDK 설치
https://www.oracle.com/kr/java/technologies/javase-downloads.html  
위 링크에 접속하여 설치할 버전을 선택한 후 설치할 PC의 운영체제에 맞는 버전을 설치
 
### 1-2. eclipse 설치
https://www.eclipse.org/downloads/  
위 링크에 접속하여 eclipse IDE 패키지를 설치한 후 *Eclipse IDE for Java Developers* 설치  
 
## 2. 프로젝트 생성
eclipse를 실행한 후 새 프로젝트를 생성한다.  
Ctrl + N 단축키를 눌러 Java Project를 선택한 후 프로젝트 이름을 기재한다.  
나머지 설정 값은 기본으로 둔채 Finish를 누른다.
 
프로젝트가 생성되고 나면 프로젝트 아래 src 아래에 Ctrl + N 단축키를 눌러 Class를 생성한다.
 
## 3. 소스코드
```
public class HelloWorld {
	public static void main(String[] args)
	{
		System.out.println("Hello World!");
	}
}

```
 
## 4. Run
Ctrl + F11 단축키를 눌러 코드를 실행시킨다.  
아래 콘솔창에 Hello World가 나타나는 것을 확인할 수 있다.
 
