Types
변수 : 메모리 주소의 별명
datatype : 데이타 길이

먼소리임..??? ;;;;

*Types -> 객체지향에서 구현하는 방식. 
Role(역할) : 형을 통해 역할을 묘사함 ex) enum, class
Responsibility(수행할,,책임): 형을 통해 로직을 표현함 ex) hashmap, 함수, 
Message: 형을 통해 메세지를 공유함 ex)특정 역할 , 책임끼리 협력할때..
Protocol: 객체 간 계약을 형을 통해 공유함

*supported types 
static : 단 한 개의 인스턴스가 존재
- 주의 : thread-safe 가아님. (동시성문제를해결해야함)
- factory, utility..인 경우..
enum : 제한된 수의 인스턴스가 존재
- 클래스와 동일
- enum 초기화는 컴파일시 결정됨
- static 초기화보다 빠름
- thread-safe 동시성 보장..
- 단점 : 제네릭에 사용 불가
class : 무제한의 인스턴스가 존재

* Condition(조건) 
1. 조건 분기는 결코 제거 할수없다...(if 
2. 조건 분기에 대한 전략은 두 가지 뿐이다.
- 내부에서 응집성있게 모아 두는 방식 (함수안에서 조건처리)
  장점: 모든 경우의 수를 한 곳 에서파악할수있다. 
       응집성이 높음..
  단점: 분기가 늘어날 때마다 코드가 변경된다. 
       추가 될 때 마다 테스트를 다시 시작 해야함
```ruby
 void processCondition(String condition){
    if(condition.equals("a")){
        a();
    }else if(condition.equals("b")){
        b();
    }else if(condition.equals("c")){
        c();
    }else if(condition.equals("d")){
d();
}else if(condition.equals("e")){
e(); }
```
- 외부에 분기를 위임하고 경우의 수 만큼 처리기를 만드는 방식 (함수 밖에서 조건 처리), 
ex) 전략패턴, 상태패턴.
  장점 : 분기가 늘어날 때마다 처리기만 추가하면 된다. 
  단점 : 모든 경우의 수를 파악할 수 없다.
```ruby
void main(){
    String v = "c";
Runnable run = null; if(v.equals("a")){
        run = new Runnable(){public void run(){System.out.println("a");}};
    }else if(v.equals("b")){
        run = new Runnable(){public void run(){System.out.println("b");}};
    }else if(v.equals("c")){
        run = new Runnable(){public void run(){System.out.println("c");}};
    }
    processCondition(run);
}
void processCondition(Runnable condition){//유틸리티, 변화가 적은 코드
    condition.run();
}
```

Responsibility Driven(책임기반의 개발)
value = responsibility
- 시스템의 존재 가치는 사용자에게 제공되는 기능
- 사용자가 사용할 기능 = 시스템의 책임 
- 시스템 차원의 책임을 더 작은 단위의 책임(기능,함수)으로 분할 
- 해당 책임을 추상화하여 역할을 정의함. 
- 역할에 따라 협력이 정의됨.





