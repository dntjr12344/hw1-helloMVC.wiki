Welcome to the hw1-helloMVC wiki!

싱글톤의 스레드를 공유하면서 그 곳에 있는 인스턴스에 고객 정보를 저장합니다.
index.jsp에서 registerForm 으로 가게되면 정보들을 입력 후 버튼을 눌러 submit을 진행합니다.
submit을 진행하게 되면 form 태그의 action 부분으로 인해 DoRegister 로 넘어가게 되고, 이 곳에서는 
registerForm에서 입력했던 고객 정보들을 getParameter 메소드로 받아온 다음 동시에 CustomerService의 getInstance 메소드를 이용하여 
service 객체를 생성하고, getParameter로 받아온 정보들을 저장한 customer 객체도 하나 생성한 다음 addCustomer 메소드를 이용하여 customer 에 
저장된 정보들을 인스턴스에 갱신합니다. 이 과정에서 customer값이 null이 아니라면 registerSuccess.jsp 로 넘어가게 됩니다.
registerSuccess.jsp 에선 다시 index.jsp로 돌아갈 수 있는 하이퍼 링크가 있고, 이렇게 고객 정보를 저장한 상태에서 loginForm으로 가서 
id 와 password를 입력하면 service 객체와 customer 객체를 동일하게 생성 후 login 메소드로 받은 정보가 저장된 정보들과 일치하는지 검사합니다.
검사 후 문제가 없다면 loginSuccess.jsp로 넘어가게 됩니다. 싱글톤 스레드와 인스턴스를 이런 식으로 사용할 때 어떻게 코드를 구성해야 하는지
알 수 있어서 매우 유익했던 과제였습니다.