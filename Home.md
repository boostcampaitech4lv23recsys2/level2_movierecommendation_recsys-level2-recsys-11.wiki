
## 1-3. 평가 지표

![Untitled](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/366a40c3-e412-4ae4-80aa-776ee96fee88/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20230213%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20230213T051659Z&X-Amz-Expires=86400&X-Amz-Signature=102b4fb81f140974603aad35cbb7bd904f967879960184bc595dac834af3cfb8&X-Amz-SignedHeaders=host&response-content-disposition=filename%3D%22Untitled.png%22&x-id=GetObject)

- Recall@10 - 각 유저에 대해 10개의 영화를 추천하고, 이는 각 유저의 Recall 지표에 대한 평균을 통해 평가된다.
- 통상적인 Recall 지표는 유저가 관심 있는 모든 아이템 중에서 모델이 추천한 아이템 k개가 얼마나 포함되는지의 비율을 의미한다.
- 그러나 대회에서는 k와 사용자가 사용한 아이템 수 $|I_u|$ 중 최소값을 분모로 사용함으로써 지표의 값을 최대 1이 되도록 고정하였다.
    
    이는 유저마다 정답 데이터의 갯수가 다르더라도 Recall 지표가 0과 1 사이로 나오도록 정규화(normalize)하는 효과를 가진다.
    

## 1-4. 장비 정보

- GPU: Tesla v100 / 30.0 GB
- RAM: 88 GB

## 1-5. 개발 환경

- <img src="https://img.shields.io/badge/github-181717?style=for-the-badge&logo=github&logoColor=white"><img src="https://img.shields.io/badge/vsc-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white"><img src="https://img.shields.io/badge/anaconda-44A833?style=for-the-badge&logo=anaconda&logoColor=white"><img src="https://img.shields.io/badge/w&b-FFBE00?style=for-the-badge&logo=weightsandbiases&logoColor=white">
- GitHub, VScode, Anaconda
- WandB / WandB Sweep (model monitoring, tuning)