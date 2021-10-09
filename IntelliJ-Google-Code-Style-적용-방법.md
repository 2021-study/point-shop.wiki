# 1. intellij-java-google-style.xml 를 직접 IDE에 적용
* 참고 사이트 : https://velog.io/@injoon2019/IntelliJ%EC%97%90-Google-Java-Style-Guide-%EC%A0%81%EC%9A%A9%ED%95%98%EA%B8%B0
* 주의 : 기본 Default의 경우 Tab Size와 indent가 2로 설정이 되어 있으므로, 설정 적용전 XML에 해당 값을 '4'로 조정하거나 위의 가이드 처럼 설정에 들어가서 indent 사이즈 조정이 필요하다.
  * https://github.com/google/styleguide/blob/gh-pages/intellij-java-google-style.xml

![intellij_google1](https://user-images.githubusercontent.com/16380977/136655058-3572160f-5630-4a55-b978-6ca2ea856fe1.jpg)

# 2. IntelliJ google-java-format 플러그인 사용


* 플러그인 마켓플레이스에서 ```google-java-format``` install 하고 IDE를 재시작합니다. 

![image](https://user-images.githubusercontent.com/16380977/136655288-c615a75e-8a2d-4b93-a195-579a68aa131e.png)

* google-java-format Settings에서 enable 설정을 잡고 코드 스타일은 ```Android Open Source Project (AOSP) style``` 로 설정해줍니다.
  * (그냥 디폴트 설정시 Indent가 2/2 로 잡히는 문제가 발생합니다.)

![image](https://user-images.githubusercontent.com/16380977/136655244-6d16dbac-a692-47cd-ba09-ea87a7c9e997.png)

* 파일 작성 후 ```ctrl``` + ```alt``` + ```L``` 을 눌러서 자동 포맷변환을 해줍니다.