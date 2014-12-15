https://docs.angularjs.org/guide

# [Conceptual Overview](https://docs.angularjs.org/guide/concepts)

* Template  :  HTML 과 추가적인 마크업(Tag)

* Directives : HTML 확장 사용자 정의 Attribute 와 Element

      `Element : <div></div> 보통 DOM(Document Object Model)를 말함`

      `Attribute :  <div name="thisIsAttribute"></div>  name, id 등의 마크업의 속성을 말함`

      `확장된 Attribute : <div ng-model="user"></div> ng-model 과 같이 확장 속성`

* Model   : View 또는 User Interaction 에 의해 보여지는 Data

* Scope   : Model 이 저장되는 Context. Controllers, directives, expressions 이 접근 가능함

* Expressions : Scope 에서 접근 가능한 변수, 함수

* Compiler : Template 파싱, Directive 와 Expression 인스턴스화

* Filter : 화면의 데이터를 포매팅

* View : 사용자가 보는 화면(DOM)

* Data Binding : Model 과 View 사이 데이터 Sync

* Controller : View 뒤의 비지니스 로직. expression 과 directive 에 변수와 함수들을 제공한다.

* Dependency Injection : 오브젝트 또는 함수 생성 및 Wire

* Injector : DI 컨테이너

* Module : 컨테이너 for controllers, services, filters, directives

* Service : 재사용 가능한 비지니스 로직 View 와 독립



             
# 참고자료
* AngularJS Performance in Large Applications : https://www.airpair.com/angularjs/posts/angularjs-performance-large-applications?utm_source=javascriptweekly&utm_medium=email