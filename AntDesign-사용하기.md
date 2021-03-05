# **NodeSNS 페이지의 디자인을 위해서 Ant Design을 사용한다.**

### **1. antd 패기지 설치**
![캡처](https://user-images.githubusercontent.com/49298852/110074125-0708a080-7dc4-11eb-8f00-a9dee1432ee3.JPG)
 프로젝트 터미널에서 `npm i antd`를 사용해서 antd를 설치해준다.
### **2. 홈페이지 접속**
 https://ant.design/ 페이지 링크로 접속한다. 
![캡처](https://user-images.githubusercontent.com/49298852/110074040-d9235c00-7dc3-11eb-8611-9a4da221e49d.JPG)
 위의 페이지에서 component 페이지로 들어가면 기능 별로 구현 되어있는데 필요한 기능을 선택해서 사용한다.
![제목 없음](https://user-images.githubusercontent.com/49298852/110074577-c6f5ed80-7dc4-11eb-885f-3413bd111481.png)
 component 페이지에서 Button 항목 중 원하는 항목 아래에 보면 `<>`표시가 있는데 클릭하면 코드 사용 예시가 들어있다.
### **3. 필요한 기능 가져와서 사용하기**
 `import {Form,Input,Checkbox,Button} from 'antd';`
 위와 같이 필요한 기능을 가져왔으면 이제 해당되는 태그를 사용할 수 있다.
![캡처](https://user-images.githubusercontent.com/49298852/110075398-1a1c7000-7dc6-11eb-9533-b138841ef0a3.JPG)
### **4. css 적용하기**
 위의 과정을 통해 기능을 구현하더라도 css는 적용되지 않은 채로 나오게 된다.
 홈페이지에서 Getting started로 들어가서 추가로 css 링크를 가져온다.
![캡처](https://user-images.githubusercontent.com/49298852/110076091-3f5dae00-7dc7-11eb-9322-5f6ac9a0b8db.JPG)
 위의 캡처에서 파란색 부분을 클릭하면 css 링크가 있는 페이지로 넘어가는데 거기서 필요한 css링크를 가져오면 된다.
 복사해온 링크를 head 부분에 추가해주면 css가 적용된다.
![캡처](https://user-images.githubusercontent.com/49298852/110075877-e0983480-7dc6-11eb-9fae-2300a9d84863.JPG)