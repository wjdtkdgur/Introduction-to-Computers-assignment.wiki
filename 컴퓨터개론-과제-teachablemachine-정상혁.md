# 남성과 여성을 구분하는 ai 프로젝트

# 1. 지도학습 Supervised Learning 
지도학습이란 기계를 학습시키는 방법의 종류이며 일정한 답을 정해두고 학습시키는 방법입니다.

과거의 데이터를 학습하여 미래를 예측하는 것처럼 지도학습은 인과관계를 학습시키는 것입니다.

[[지도학습](url)](https://www.youtube.com/watch?v=hnc1DGz9UCU)

-------------------------------------------------------------------------------
# 2. 데이터 라벨링 남성(차은우) , 여성(윈터)

각 클레스를 남성과 여성으로 정의시켜 과제를 수행하였음

데이터를 학습 시키기위해 file 기능으로 각각 남성과 여성의 이미지를 6장 이상씩 학습시켰습니다.

데이터 라벨링은 ai가 학습하기 쉽게 데이터를 이름을 정의해서 학습을 쉽게 만드는 과정입니다.
- 남성 데이터 6장
- 여성데이터 7장 
<img width="1549" height="850" alt="image" src="https://github.com/user-attachments/assets/4fdf30ff-8ce2-407e-967b-871da4f7ea8c" />


# 3. test 평가 

자신의 결과물을 객관적으로 판단하는 과정이라고 생각합니다 

학습을 완료한 후 preview 페이지에서 평가하였습니다. 

학습에 사용된 사진은 100% 로 남성과 여성을 구분하지만 

학습에 사용되지 않음 사진은 약간의 오차가 있는 것을 확인할 수 있었습니다. 

# 학습된 사진
<img width="320" height="393" alt="image" src="https://github.com/user-attachments/assets/17c09f9b-c87b-4069-a0a9-fae010c174ea" />

# 학습되지 않은 사진 
<img width="326" height="405" alt="image" src="https://github.com/user-attachments/assets/b7dda273-103d-48a4-97c0-a95846af605f" />

# 4. 웹페이지 배포 
자신이 만들어낸 결과물을 세상에 공개하는 행위

학습된 모델을 웹페이지에 적용하여 배포하였습니다.

https://computers-oasis.netlify.app/ 

```c
tm-my-image-model/
 ├── index.html
 └── my_model 
     ├── metadata.json
     ├── model.json
     └── weights.bin
```
# 5. 배운점 
ai에게 특정 사물이나 성별을 학습 시키고 즉각적이고 간단하게 결과를 볼 수 있다는 것이 굉장히 흥미로웠습니다.
ai가 학습하여 그 결과물을 보기까지 긴 시간이 걸린다고 생각하였는데 구글의 teachable machine으로 빠르게 학습 시키는 것이 흥미로웠습니다.
완벽하게 ai가 특정 사물이나 인물을 구분하기까지는 다량의 정보가 필요하다는 것을 배우게 되었습니다.
