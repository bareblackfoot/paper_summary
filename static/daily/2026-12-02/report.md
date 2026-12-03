# 오늘의 arXiv Top 15: 2026-12-02 (수)

> 대상: cs.CV, cs.LG, cs.RO, cs.CL, cs.AI 의 **New submissions 전수 평가**

**신규 논문 수: 전체 814편 → 중복 제거 후 814편 (이번 평가 대상 814편)**

| 카테고리 | New submissions |
|---|---|
| cs.CV | 292 |
| cs.LG | 189 |
| cs.RO | 115 |
| cs.CL | 67 |
| cs.AI | 151 |

---

## Top 15

### 1. Reciprocal World-Action Pretraining for Action-Only Control Across Embodiments (82점)

[arXiv](https://arxiv.org/abs/2612.00657) · [PDF](https://arxiv.org/pdf/2612.00657) · [alphaXiv](https://www.alphaxiv.org/abs/2612.00657) (요약 있음) · [코드](https://github.com/lixuan27/JAM-official)

- **저자**: Lixuan He, Howard Ji, Howard Xiao, Chenyuan Zhou, Yang You, Yi Ma, Yining Hong, Gordon Wetzstein 외 1명
- **분야**: World Model · robotics relevance 10/10 · 1차 스크리닝 80점
- **읽은 원문**: PDF 전문

> world stream과 action stream이 매 layer에서 서로를 읽게 하고 2D Motion Track을 함께 예측하게 해 world action model을 pretraining함. 두 stream을 떼어 놓은 같은 조건의 모델보다 VLA-Arena 성공률이 46.6%에서 53.0%로 오르고, 미래 영상을 만들지 않고도 행동을 고를 수 있음.

**무슨 문제인가**

World Action Model(WAM)은 미래 관측과 로봇 action을 한 모델에서 함께 예측하는 방식임. 기존 WAM은 한 modality를 다른 modality의 조건으로만 쓰거나, 두 modality를 한 token 열에 섞어 같은 residual로 처리함. 앞의 방식은 정보가 한 방향으로만 흐르고, 뒤의 방식은 차원이 큰 영상 신호가 작은 action 신호를 덮음. 또 로봇마다 action 좌표가 달라서, action이 화면에 어떤 변화를 만드는지를 여러 embodiment에 걸쳐 배우기 어려움.

**어떻게 푸나**

JAM(Joint World-Action Modeling)은 영상 생성 모델 Wan2.2-TI2V-5B를 물려받은 world stream과 새로 만든 action stream으로 이루어짐. 입력은 현재 관측, 언어 지시, proprioceptive state이고, 출력은 미래 영상 latent, 32 step action chunk, 2D Motion Track임. 두 stream은 projection과 residual을 따로 둠. 매 layer에서는 MM-DiT 방식의 joint attention(두 stream의 token을 합쳐 한 번에 attention하는 방식)으로 상대 stream의 key와 value까지 함께 봄. 언어는 두 stream에 각각 cross-attention으로 들어감. Motion Track은 보이는 점이 관측 시점 위치에서 화면상 얼마나 움직였는지와 보이는지 여부를 담은 값이라 로봇 팔과 사람 손에 똑같이 쓸 수 있음. 그래서 action label이 없는 사람 1인칭 영상도 영상과 track만으로 pretraining에 넣음. 세 target에 noise를 따로 걸어 rectified flow로 학습하므로, 추론 때 noise 수준만 바꿔 같은 network를 여러 용도로 씀. 미래 영상을 noise로 고정하면 action-only policy가 되고, 실제 관측한 미래로 고정하면 inverse dynamics model이 됨.

**결과**

- coupling 방식만 바꾼 6개 모델을 140K step씩 pretraining해 VLA-Arena(난이도 3단계의 언어 지시 단일 팔 과제 11개 suite) 성공률을 비교함. 양방향 JAM은 53.0%, 두 stream을 떼어 놓은 모델은 46.6%임. 한 방향만 연결한 두 모델은 45.2%와 41.9%로 떼어 놓은 모델보다도 낮음.
- 같은 weight를 재학습 없이 action-only로 쓰면 RoboCasa-GR1(humanoid 탁자 과제 24개) 성공률이 joint sampling의 39.3%에서 47.6%로 오름. RoboCasa365 Atomic(mobile manipulation)에서는 49.7% 대 48.8%로 95% binomial 신뢰구간(±3.3)이 겹침. world stream은 계속 돌아가므로 계산량은 줄지 않음. RoboCasa-GR1 비교표에서 JAM(39.3%)은 GR00T-N1.5(48.0%)와 StarVLA(47.8%)보다 낮음.
- VLA-Arena 평균 성공률은 53.0%로 π0(44.6%), π0.5(44.3%), Motus(38.9%)보다 높음. RoboTwin 2.0(양팔 조작) randomized 장면에서는 28.2%로 π0.5의 45.2%보다 낮음.
- 실제 Franka 팔에서 과제 5개를 과제당 시연 50개로 LoRA fine-tuning하고 과제당 20회 평가함. 100회 중 성공 횟수는 JAM 71회, π0.5 52회, LingBot-VA 49회, Fast-WAM 3회임.

**한계**

실로봇 평가는 Franka 팔 하나의 탁자 과제 5개뿐이고, 시각 교란이 큰 RoboTwin 2.0 randomized 장면과 RoboCasa-GR1에서는 가장 강한 VLA보다 낮음. 사람 영상의 기여는 따로 떼어 보이지 않았고, 미래 영상 예측 loss(world loss)의 유무 비교는 20K step 단일 seed 실험임. 벤치마크마다 따로 fine-tuning하므로 하나의 policy가 모든 embodiment를 그대로 다루는 것은 아님.

**누리랩 연구와의 연결**

- 미래 영상을 noise로 두거나 관측값으로 고정하는 것만으로 한 network를 policy와 inverse dynamics model로 바꿔 쓰는 구조임. 예측한 미래와 실제 관측을 비교하는 failure detection이나 test-time 검증에 붙여 볼 수 있음.
- Motion Track으로 사람 영상과 로봇 시연을 같은 target에 묶는 방식은 cross-embodiment VLA pretraining과 object-centric motion 표현 연구에서 비교 대상이 됨.

*대표 그림: 측정 결과가 아니라 JAM의 방법 구조를 그린 그림임. 9개 dataset의 로봇·사람 데이터가 두 stream으로 들어가 joint attention으로 서로를 읽고, 미래 영상·action chunk·Motion Track을 함께 출력하는 흐름을 그림.*

---

### 2. WASD: Writing Agents Steer Dreams (82점)

[arXiv](https://arxiv.org/abs/2612.02446) · [PDF](https://arxiv.org/pdf/2612.02446) · [alphaXiv](https://www.alphaxiv.org/abs/2612.02446) (요약 있음) · [프로젝트 페이지](https://wasd-tasl.github.io/)

- **저자**: Xi Lin, Zhixu Li, Wenqian Zhang, Zhenghao Ni, Dayong Fang, Jiachen Li
- **분야**: World Model · robotics relevance 10/10 · 1차 스크리닝 72점
- **읽은 원문**: PDF 전문

> 범용 agent가 World Action Model의 상상 미래 영상을 직접 고쳐 써서 실패 상태에서의 복구 행동을 이끌게 함. 재학습 없이 공개 WAM인 OpenWAM의 LIBERO-Recover 전체 성공률을 52.2%에서 67.0%로 올리고, 실제 Franka에서 60회 중 성공을 9회에서 48회로 늘림.

**무슨 문제인가**

GPT 같은 범용 agent는 공간·과제 추론은 잘하지만 느려서 closed-loop 제어에 직접 넣기 어려움. 반대로 imitation으로 배운 robot foundation model은 제어 주기로 행동을 내지만, 잡기에 실패한 뒤 같은 out-of-distribution 상태에서는 잘 복구하지 못함. 둘을 잇는 흔한 통로는 언어 지시나 agent의 직접 행동 출력임. 언어는 policy가 잘 따르지 않고, 행동 출력은 느린 모델을 제어 루프에 넣게 되므로 둘 다 복구에 쓰기 어려움.

**어떻게 푸나**

WASD(Writing Agents Steer Dreams)는 미래 영상과 action chunk를 함께 denoising하는 World Action Model(WAM)을 대상으로 함. WAM을 재학습하지 않는 WASD-Zero에서 agent(GPT-6)는 WAM이 실행 전에 만든 미래 frame 몇 장, 현재 head·wrist 이미지, gripper 상태를 읽고 계획이 맞는지 판단함. 계획이 틀리면 agent가 현재 이미지에서 목표 물체를 다시 찾고, 이미지 좌표 waypoint로 된 경로(route) 또는 '여기서 멈추고 잡기'(stop-and-close) 편집을 씀. 편집은 로봇 kinematics로 팔을 그려 넣은 미래 frame으로 바뀌고, WAM 자신의 video encoder로 latent가 되어 denoising 내내 해당 미래 위치에 고정됨. WAM 가중치는 그대로이고 행동은 WAM이 만듦. agent는 첫 행동 직전과 gripper 손가락 위치로 감지한 잡기·떨어뜨림 실패 직후 두 번만 로봇을 세우고 개입함. WASD-Tune은 WASD-Zero가 성공시킨 rollout(35%), agent가 쓴 simulator skill code로 만든 데이터(15%), 공식 LIBERO demonstration(50%)으로 WAM을 post-training함. 이후 작은 calibration split에서 과제마다 guidance를 켤지 끌지 정하는 task gate를 붙임.

**결과**

- LIBERO-Recover(LIBERO 조작 과제를 policy가 만든 실패 상태에서 시작시키는 복구 benchmark) 전체 성공률이 OpenWAM은 52.2%에서 67.0%로, Cosmos는 42.7%에서 61.4%로 오름. 재학습 없이 얻은 값임. 정답 demonstration 이미지로 계속 이끄는 oracle guidance는 66.4%이며, WASD-Zero와의 차이는 유의하지 않다고 보고됨(p=0.44).
- 같은 수정을 미래 이미지 대신 한 chunk짜리 text 지시로 넘기면 짝지은 episode에서 성공률이 15.3퍼센트포인트 내림. agent에게 더 큰 역할을 주는 Harness VLA를 OpenWAM에 붙인 경우는 47.3%, GPT를 policy로 직접 쓰는 경우는 23.5%임. episode당 median token은 WASD-Zero 30.2k, Harness 1.30M, GPT-as-Policy 10.06M임.
- OpenWAM 기준 WASD-Tune의 LIBERO-Recover 전체 성공률은 71.8%로, 공개 복구 demonstration으로 단순 post-training한 경우(50.1%)보다 높음. Recover-Goal 성공률은 원래 OpenWAM의 28.2%에서 55.4%로 오름. 깨끗한 초기 상태에서 시작하는 표준 LIBERO Goal 성공률은 원래 99.0%에서 WASD-Tune의 post-trained WAM이 88.0%, 단순 post-training이 72.0%로 내림.
- 실제 Franka Research 3에서 잘못 고르기 쉬운 장면으로 만든 과제 3개를 과제당 20회 평가함. 같은 WAM 가중치로 성공이 60회 중 9회에서 48회로 늘었고, 현실에서는 image-editing model이 편집 frame을 그림.

**한계**

oracle guidance를 줘도 Goal suite는 36.4%에 그쳐서, 계획 수정만으로는 WAM에 없는 실행 skill을 채우지 못함. WASD-Tune의 skill 데이터는 simulator에서 agent가 코드를 돌려 만든 것이라 실로봇에서 같은 방식으로 모을 수 있는지는 보이지 않았고, 실로봇 실험은 WASD-Zero만 과제 3개로 함. 개입 시점이 gripper 기반 잡기 실패 감지에 기대므로 다른 종류의 실패에서는 확인 불가함.

**누리랩 연구와의 연결**

- failure detection·recovery와 test-time steering을 world model의 상상 미래를 편집하는 방식으로 묶은 사례임. 상상 미래를 개입 지점으로 쓰는 설계는 VLA failure recovery 연구에서 언어 기반 수정과의 비교 baseline으로 바로 쓸 수 있음.
- 성공한 guided rollout을 다시 post-training 데이터로 쓰는 고리는 agent 피드백으로 policy를 개선하는 language feedback 기반 learning 연구와 직접 이어짐.

*대표 그림: 측정 결과가 아니라 방법 개념을 그린 그림임. 주황색 WAM의 상상 미래 frame들 중 일부를 agent가 파란색으로 고쳐 쓰면 성공(체크)으로, 고치지 않은 원래 상상은 실패(X)로 이어지는 흐름과 post-training 화살표, +19.6% 표시를 보여 줌.*

*영상: [프로젝트 페이지에서 가져온, 외부 카메라로 찍은 상자·바구니 과제의 guided 실행 한 회 영상임.](https://blog-media.assets.alphaxiv.org/videos/01a236a1-b57c-7c0c-8e93-ff9e9a5fc0d7/d089ab86-3dc6-48ee-8146-87e5640931f9) (alphaXiv 요약에서 가져옴)*

---

### 3. Steering Policies with Emergent Registers (81점)

[arXiv](https://arxiv.org/abs/2612.01958) · [PDF](https://arxiv.org/pdf/2612.01958) · [alphaXiv](https://www.alphaxiv.org/abs/2612.01958) (요약 있음) · [프로젝트 페이지](https://three-bee.github.io/registeer_website)

- **저자**: Bahri Batuhan Bilecen, Korrawe Karunratanakul, Vasileios Choutas, Thabo Beeler, Bernt Schiele, Jan Eric Lenssen, Siyu Tang
- **분야**: VLA · robotics relevance 10/10 · 1차 스크리닝 78점
- **학회**: ICLR 양식 (추정) · 근거: 제목 전체 대문자, 1단 구성
- **읽은 원문**: PDF 전문

> VLA의 action token이 정보가 거의 없는 이미지 patch(padding 테두리 등)에 attention을 몰아준다는 점을 찾고, 그 patch에 test-time residual을 더해 고정된 VLA를 원하는 방향으로 움직이게 함. 물체 위치를 바꾼 LIBERO-PRO에서 OpenVLA 성공률을 0%에서 65%로 올림.

**무슨 문제인가**

VLA는 학습 때 본 배치와 다른 물체 위치, 새 물체, 새로 생긴 금지 구역 앞에서 엉뚱한 곳으로 팔을 뻗는 일이 잦음. 조건이 바뀔 때마다 다시 학습시키면 데이터와 계산이 많이 들기 때문에, 가중치를 고정한 채 배포 시점에 방향만 알려 주는 test-time steering이 연구되어 옴. 기존 steering 방법(Flow Control, FRS, DSRL 등)은 flow의 초기 조건, latent noise, reference action처럼 action 생성 과정을 직접 건드림. 그래서 flow/diffusion head가 없는 autoregressive VLA에는 쓸 수 없고, 운반 도중 반복 교정이 약하거나 jerk가 커지는 문제가 있었음.

**어떻게 푸나**

저자들은 먼저 π0, π0.5, GR00T N1.6에서 action query가 이미지 patch에 주는 cross-attention을 모든 head·layer·denoising step에 걸쳐 평균 냄. 그 결과 attention이 물체가 아니라 padding 테두리나 정적인 배경 patch에 몰리는 것을 확인하고, 이 위치를 action register라고 부름. ViT의 register와 달리 따로 학습된 token이 아니라 일반 이미지 patch이며, value norm이 아니라 attention 집중도로 고름. action register 위치는 RoboLab(시뮬레이션 조작 과제 120개 모음)의 과제 6개 모두에서 attention 상위 10%에 드는 patch로 정하고, 이후 모든 과제에서 고정함. RegiSteer는 3D waypoint가 주어지면 현재 end-effector에서 waypoint로 향하는 방향을 계산함. 이어서 vision encoder 출력 중 register 위치에만 카메라별 residual δ를 더하고, denoising 과정을 펼쳐 action chunk를 만든 뒤 Jacobian으로 end-effector 이동량을 근사함. 이 이동이 원하는 방향으로 얼마나 나아가는지를 loss로 삼아 역전파 한 번으로 δ를 구하고, 그 δ로 다시 생성한 chunk를 실행함. OpenVLA처럼 이산 action bin을 고르는 autoregressive VLA에서는 bin 확률의 가중 평균으로 gradient를 구하고, 실행에는 원래 이산 decoder를 씀. 물체 근처에 오면 steering을 멈추고 grasp는 VLA에 맡기며, 가중치는 끝까지 고정됨.

**결과**

- π0.5에서 action query와 register 사이의 attention을 가리면 예측 궤적이 평균 약 19% 바뀜. 수가 훨씬 많은 일반 이미지 token 쪽 attention을 가리면 약 8%만 바뀜. 두 값은 RoboLab 과제 5개의 평균임.
- RoboLab 과제 120개에서 π0, π0.5, GR00T N1.6 세 policy에 적용함. policy와 과제 범주 조합 18칸 중 17칸에서 물체 배치율(OBJ%)이 가장 높고, 1칸은 Flow Control과 같음. 예로 π0.5의 관계 과제에서 OBJ%가 15.8%에서 21.7%로, 과제 성공률이 3.4%에서 6.5%로 오름.
- LIBERO-PRO swap(LIBERO 시뮬레이션 조작 과제의 물체 위치를 학습 때와 다르게 바꾼 변형)에서 OpenVLA의 성공률이 0%에서 65.0%로 오름. 가장 강한 비교 대상인 IK-EE(waypoint를 inverse kinematics로 바로 따라가는 방법)는 60.0%이며 차이는 유의하지 않음.
- 실제 SO-101 로봇에서 MolmoAct2에 적용함. 과제 4개, 총 20회 시도에서 15회 성공했고, MolmoAct2 단독은 8회, IK-EE는 5회임. IK-EE와의 차이는 Fisher exact test로 p=0.004임.

**한계**

RoboLab의 절대 성공률은 여전히 낮고(π0.5 관계 과제 6.5%), 과제 성공률 향상은 배치율 향상보다 고르지 않음. 방향 정보는 multi-view mask로 삼각측량한 3D waypoint에 기대며, base VLA에 없는 grasp 능력은 보충하지 못함. 실로봇 실험은 저가 SO-101 팔 한 종류와 과제 몇 개뿐이고, action register가 왜 생기는지는 설명하지 못함. π0에는 register가 나타나지만, 구조가 가까운 다른 PaliGemma 기반 flow policy 하나에는 나타나지 않음(모델 이름은 본문에서 확인 불가).

**누리랩 연구와의 연결**

- 가중치를 고정한 VLA를 test-time에 한 번의 역전파로 교정하는 방법이라 test-time optimization과 failure recovery 연구에 바로 쓸 수 있음. 실패를 감지한 뒤 방향 교정이나 keep-out 제약을 register residual로 거는 실험으로 이어 갈 수 있음.
- attention masking으로 어떤 visual token이 행동을 좌우하는지 가려낸 분석은, VLA 내부 표현을 counterfactual하게 건드려 원인을 찾는 연구의 실험 틀로 쓸 수 있음.

*대표 그림: RoboLab 과제 3개(플라스틱 병 정리, 망치 정리, 큐브·블록 정리)에서 π0.5에 RegiSteer, IK-EE, Flow Control, FRS를 적용한 rollout 장면을 비교한 정성 결과 그림임. 각 칸 오른쪽 아래의 배치 개수는 RegiSteer가 3/3, 2/2, 6/7이고 나머지 방법은 0/3~2/3, 0/2~1/2, 5/7~6/7로 보이며, 한 episode씩의 예시임.*

---

### 4. Contact-WAM: Unifying Geometry and Touch in World Action Models (80점)

[arXiv](https://arxiv.org/abs/2612.01086) · [PDF](https://arxiv.org/pdf/2612.01086) · [alphaXiv](https://www.alphaxiv.org/abs/2612.01086) (요약 있음) · [프로젝트 페이지](https://roboforce-ai.github.io/contact-wam/)

- **저자**: Arman Akbari, Fan Zhang, Christopher Hazard, Haoming Li, Mahimana Bhatt, Cheng Fei, Yu Ding, Jian Zheng
- **분야**: World Model · robotics relevance 10/10 · 1차 스크리닝 78점
- **읽은 원문**: PDF 전문

> 미래 RGB뿐 아니라 3D pointmap, DINO feature, 촉각까지 action과 함께 예측하는 10.5B world action model을 만들고, action은 한 번의 forward pass로 뽑음. 실제 UR5e 커넥터 삽입에서 USB 90%, Ethernet 80%를 기록해 같은 demonstration으로 fine-tuning한 π0.5의 23%, 13%를 넘김.

**무슨 문제인가**

World action model(WAM)은 미래 관측과 action을 함께 생성해 policy가 세상이 자기 움직임에 어떻게 반응하는지 배우게 하는 모델임. 그런데 기존 WAM 대부분은 미래 카메라 영상만 예측함. 커넥터 삽입 같은 contact-rich 조작은 부품을 맞추는 3D 형상과, gripper에 가려 카메라로는 안 보이는 접촉 상태에 성공 여부가 달림. 기존 연구는 형상이나 촉각 중 하나만 더했고, 둘을 한 모델에 넣으면 촉각 데이터 부족, 센서 간 신호 차이, 여러 modality를 denoising하는 데 드는 지연이 문제가 됨.

**어떻게 푸나**

Contact-WAM은 언어 지시, RGB, RGB에서 뽑은 pointmap(픽셀별 3D 좌표)과 DINOv3 feature, 로봇 상태, 선택적으로 양쪽 finger의 촉각 이미지를 입력으로 받음. 출력은 각 modality의 미래 값과 action chunk이고, 모든 stream을 flow matching으로 학습하되 stream마다 noise 수준을 따로 뽑음. 촉각이 아닌 stream은 폭 3072의 shared transformer가 처리하고, 촉각은 폭 1024의 별도 tactile expert가 처리함. 둘은 Mixture of Transformers(MoT: 층마다 weight는 따로 두고 attention만 함께 계산하는 구조)로 연결됨. 학습 샘플의 15%에서 촉각을 빼서 센서 없는 로봇에도 같은 모델을 씀. action은 ODE decoder가 만듦: 모델을 한 번 돌려 얻은 action token의 hidden state를 읽고, 제어 tick마다 action 변화량을 예측해 적분함. 데이터는 공개 visuotactile 데이터셋을 41개 규칙으로 걸러 1,354시간으로 mid-training하고, 촉각 센서가 다양한 contact-rich 데이터 88시간으로 이어서 학습함. 원본 데이터에 depth가 없어서 pointmap은 Depth Anything 3로 추정한 값을 정답으로 씀.

**결과**

- 실로봇 UR5e 삽입 과제에서 방법·과제당 30회씩 평가함. 끝까지 꽂힌 비율이 USB 90%, Ethernet 80%이고, π0.5는 23%, 13%임. 같은 checkpoint에서 추론 때 촉각만 빼면 30%, 27%로 내려감. 촉각을 쓰는 다른 WAM인 N0-TWAM은 20%, 77%임.
- 플러그가 포트 테두리에 걸린 경우만 보면, Contact-WAM은 USB 80%, Ethernet 76%를 위치를 고쳐 끝까지 꽂음. 촉각을 뺀 같은 모델은 5%, 22%만 회복함.
- UniVTAC(시뮬레이션 visuotactile 조작 과제 8개)에서 모든 과제를 checkpoint 하나로 처리해 평균 성공률 90.3%를 얻음. 과제마다 policy를 따로 학습한 가장 강한 baseline N0-TWAM은 84.5%임. 단, 가장 정밀한 HDMI 삽입은 46% 대 68%로 N0-TWAM보다 낮음.
- ODE decoder는 NVIDIA B300에서 action chunk 하나를 0.31초에 만들고, 10 step flow decoding은 1.34초임. 같은 weight를 flow decoding으로 돌리면 UniVTAC 성공률이 90.3%에서 82.2%로 내려감. OpenViTac(시뮬레이션 과제 11개) ablation에서 pointmap을 빼면 USB 삽입이 58%에서 28%로 내려감.

**한계**

시뮬레이션 baseline 수치는 각 논문에서 가져온 값이라 같은 조건에서 다시 돌린 비교가 아님. 실로봇 실험은 커넥터 삽입 과제 2개뿐이고, 본문에서 코드 공개 여부는 확인 불가함. 추론 때는 미래 stream을 순수 noise로 두고 action만 뽑으므로, 예측한 미래 형상·촉각을 planning에 직접 쓰지는 않음. 무게 분류처럼 여러 번 잡은 촉각을 서로 비교해야 하는 과제는 44%로 약함.

**누리랩 연구와의 연결**

- 같은 checkpoint에서 촉각을 뺐을 때 테두리 접촉 후 회복률이 USB 80%에서 5%로, Ethernet 76%에서 22%로 내려간 결과는, 접촉 단계의 failure detection·recovery에 촉각이 필요하다는 정량 근거임. manipulation용 VLA에 촉각 stream을 붙일 때 MoT 구조와 학습 샘플의 15%에서 촉각을 빼는 방식(촉각 dropout)을 그대로 비교 대상으로 쓸 수 있음.
- 미래 pointmap·촉각을 예측하는 world model이 있으므로, 이를 추론 때 실제로 생성해 삽입 실패를 미리 판별하거나 action 후보를 고르는 test-time 검증으로 확장할 여지가 있음.

*대표 그림: 측정 결과가 아니라 방법 구조를 그린 그림임. 언어·RGB·pointmap·상태·action은 shared transformer로, 좌우 촉각 pad 이미지는 고정된 촉각 encoder AnyTouch 2를 거쳐 tactile expert로 들어감. 오른쪽에는 예측된 미래 4종(Video, DINO, Pointmap, Tactile)과, N회 flow matching 대 1회 ODE decoder의 action 생성 방식이 대비되어 있음.*

---

### 5. World Action Models Are Strong Semi-Supervised Imitation Learners (79점)

[arXiv](https://arxiv.org/abs/2612.02020) · [PDF](https://arxiv.org/pdf/2612.02020) · [alphaXiv](https://www.alphaxiv.org/abs/2612.02020)

- **저자**: Jiachen Jiang, Zheda Mai, Huminhao Zhu, Yifei Yao, Zhihui Zhu
- **분야**: World Model · robotics relevance 10/10 · 1차 스크리닝 78점
- **읽은 원문**: PDF 전문

> world action model(WAM)을 post-training할 때 demonstration 대부분의 action label을 지우고 영상만 남겨도, 모든 action으로 학습한 모델과 성능이 같다는 것을 보임. VLABench에서 action 있는 demonstration을 20%만 쓰면 5개 track 평균 성공률이 44.0%지만, 나머지를 영상만으로 더하면 60.5%로 올라 전체 action 학습(60.2%)과 같아짐.

**무슨 문제인가**

로봇 imitation learning에서 비싼 부분은 teleoperation으로 얻는 action label이며, action 없는 영상은 훨씬 쉽게 모을 수 있음. 지금까지 action 없는 영상은 주로 pretraining에 쓰였고, 목표 과제 fine-tuning에는 여전히 모든 demonstration의 action이 필요했음. 소수의 영상-action demonstration과 다수의 영상만 있는 demonstration으로 배우는 설정을 semi-supervised imitation learning(SSIL)이라 함. 기존 SSIL 방법은 inverse dynamics model(IDM)로 pseudo-action을 붙이거나 latent action을 학습해야 하므로 별도 모델이 늘고, policy가 추정된 label의 오차를 물려받음.

**어떻게 푸나**

공개 WAM인 OpenWAM의 구조를 따르고, 공개 checkpoint OpenWAM-α를 목표 과제에 post-training함. 이 모델은 미래 영상 latent를 만드는 video expert와, 그 미래 feature에 attention해서 action chunk를 만드는 action expert로 이뤄짐. 두 expert 모두 flow matching으로 학습함. attention은 action token이 video token을 보는 한 방향이라, video loss는 action 없이 frame만으로 계산할 수 있음. 그래서 mixed model은 영상-action demonstration에는 video loss와 action loss를, 영상만 있는 demonstration에는 video loss만 걸어 한 단계로 학습하며 pseudo-action은 만들지 않음. 추론 때는 video expert가 noise에서 미래를 한 번 상상하고(imagined future), action expert가 이를 보며 10 step 동안 action을 denoise함. 원리를 밝히기 위해 policy를 미래 예측과 action readout(미래에서 action을 읽는 부분)으로 나누고, 각 부분의 오차를 따로 재는 probe 2개와 expert를 서로 바꾸는 causal test를 설계함. 이 결과로 새 조건에서는 영상부터 모으고, readout 오차가 큰 조건에만 action을 더 모으라는 수집 규칙을 제안함.

**결과**

- VLABench(Franka 팔 tabletop 과제 10개 benchmark) in-distribution track, action 20% 조건의 성공률을 비교함. action 있는 20%만으로 학습한 few-action model은 60.4%, 나머지 영상을 더한 mixed model은 81.8%, 전체 action 학습은 83.8%임. 같은 WAM에 붙인 별도 IDM의 pseudo-action은 80.4%, latent action 방법 LAPA와 CLAM은 70.8%와 72.0%로 mixed model보다 낮음.
- 추론 때 미래를 상상하지 않는 current-frame policy(Fast-WAM 방식)는 같은 조건에서 영상 추가로 55.5%에서 70.2%로 오르지만 전체 action 학습(77.8%)에 못 미침. 이 policy에서는 IDM pseudo-action을 붙인 쪽(74.4%)이 영상만 더한 쪽(70.2%)보다 높음. 반면 imagined-future policy에서는 pseudo-action이 이득이 없었음(80.4% 대 81.8%). 따라서 영상만으로 충분하다는 결과는 imagined future가 있을 때만 성립함.
- 영상으로만 학습한 video expert를 고정하고 action expert를 action 20%로 학습하면 성공률이 79.4%로, few-action model(60.4%)보다 높고 mixed model(81.8%)에 가까움. 이는 성능 상한을 미래 예측이 정한다는 주장을 뒷받침함.
- RoboTwin 2.0(양팔 과제 50개) randomized 장면에서 clean 장면 action만 있는 모델은 readout 오차가 4.2배로 커지고, randomized 영상을 더해도 성공률이 45.2%임. 두 장면 유형 각각 10%에 action을 주면 89.0%로 전체 action 학습(89.1%)과 같아짐.

**한계**

모든 결과가 scripted expert를 쓴 시뮬레이션 benchmark 2개에서 나왔고, 실로봇 실험은 없음. 영상만 있는 demonstration도 같은 로봇과 같은 expert에서 나온 것이라, 사람 영상이나 다른 로봇 영상에서도 같은 결과가 나오는지는 보이지 않음. 수집 규칙의 readout 오차 판단은 조건 4개에서 본 경향일 뿐 정해진 threshold가 없고, 코드 공개 여부는 본문에서 확인 불가함.

**누리랩 연구와의 연결**

- world model을 policy 안에 넣었을 때 미래 예측과 action readout이 필요로 하는 데이터가 다르다는 분석은, VLA·WAM에서 어떤 부분을 action 없는 데이터로 채울 수 있는지 정할 때 근거가 됨.
- readout 오차를 새 조건의 과제당 영상-action demonstration 5개만으로 학습 없이 재서 새 조건의 action 필요 여부를 판정하는 절차는, 배포 중 분포 변화 감지와 failure detection 신호로 바꿔 시험해 볼 수 있음.

*대표 그림: VLABench의 "Add ketchup to the dish" 과제에서 현재 frame, 녹화된 미래, 한 번에 상상한 미래(+8~+32 action step)와 둘의 픽셀 차이 지도를 한 그림에 함께 보인 정성 예시임. 상상한 미래가 팔과 병의 배치를 대체로 따라가며, 차이는 팔 윤곽 주변에 몰리고 뒤 step일수록 커짐. 이 예시의 미래 예측 오차(e_fp)는 0.21로 표시됨. 측정 결과 표가 아니라 한 장면의 정성 예시임.*

---

### 6. World Turing Machine: Learning Read-Write Memory for 3D Worlds (79점)

[arXiv](https://arxiv.org/abs/2612.00140) · [PDF](https://arxiv.org/pdf/2612.00140) · [alphaXiv](https://www.alphaxiv.org/abs/2612.00140) · [프로젝트 페이지](https://mingrui-wu.github.io/worldtm/)

- **저자**: Mingrui Wu, Zhaozhi Wang, Shiping Fu, Kaicheng Yu, Qixiang Ye, Tong Zhang
- **분야**: World Model · robotics relevance 7/10 · 1차 스크리닝 77점
- **읽은 원문**: PDF 전문

> 장면을 볼 때마다 학습된 Writer가 고정 크기 slot memory를 고치고, Reader가 그 memory에서 임의 pose의 DINOv2 feature를 예측하는 3D world memory를 만듦. 후보 pose 탐색만으로 ViewSuite 평균 점수 68.5%를 얻어, 과제 전용으로 학습한 7B VLM인 ViewAgent보다 15.9퍼센트포인트 높음.

**무슨 문제인가**

로봇이 장면을 이해하려면 여러 시점에서 본 증거를 하나의 상태에 모으고, 아직 안 본 시점의 모습까지 예측할 수 있어야 함. VGGT, CUT3R 같은 feed-forward 3D reconstruction은 관측된 점만 다시 투영하므로, 관측이 적으면 안 본 영역이 비거나 시점 정합이 어긋남. 장면별 표현을 만드는 scene coordinate regression이나 test-time training 계열은 장면마다 최적화가 필요함. 누적된 정보를 어떻게 저장하고 꺼내고 고칠지를 학습으로 정하는 구조는 아직 부족했음.

**어떻게 푸나**

WTM(World Turing Machine)은 Neural Turing Machine의 read-write memory를 3D 장면용으로 고친 구조임. memory는 512개 slot으로 이루어지고, 각 slot은 접근 방식을 정하는 Address 벡터와 시각 정보를 담는 Content 벡터의 쌍임. Reader는 memory와 camera pose를 입력으로 받아, 그 pose에서 보일 DINOv2 patch feature를 예측함. 새 이미지가 들어오면 Reader가 먼저 그 pose의 feature를 예측하고, Writer는 이때 쓰인 attention 가중치(routing)를 그대로 재사용함. Content에는 실제 feature와 예측의 차이(residual)를 gate를 거쳐 더하고, Address는 pose와 단안 depth 추정에서 얻은 기하 정보로 방향만 바꿈. 학습은 memory 자체를 감독하지 않고, 갱신된 memory로 인접 시점(local), 이미 본 시점과 아직 안 본 시점(global)의 feature를 예측하게 해서 진행함. 추론 때 파라미터는 고정이고 장면별 적응은 memory 갱신으로만 일어남. 같은 Reader로 후보 pose들의 feature를 예측해 목표 이미지와 가장 가까운 pose를 고르면 위치 추정 head 없이 view matching이 됨.

**결과**

- ScanNet에서 관측 4장으로 memory를 만들고 떨어진 시점의 feature를 예측함. 예측 feature의 cosine similarity는 0.528로, 가장 가까운 baseline인 voxel feature memory의 0.329와 feed-forward 3D 복원 모델 VGGT-Ω의 0.273보다 높음. 같은 장면의 모든 시점 중 정답을 1순위로 찾는 비율(R@1)은 26.91%로 VGGT-Ω의 24.36%보다 높음.
- ViewSuite IVP(목표 시점을 6-DoF 공간에서 한 걸음씩 찾아가는 과제)에서 성공률이 56.8%임. 과제 전용 학습한 ViewAgent는 47.8%이고, 결정 한 번에 드는 시간은 0.3초 대 1.2초임. P2V·V2P 정확도와 IVP를 합친 ViewSuite 전체 점수(All)는 68.5%로 ViewAgent의 52.6%보다 15.9퍼센트포인트 높음.
- 같은 탐색 규칙에서 WTM 대신 VGGT-Ω나 novel view synthesis 모델 FSM-LVSM-3D를 쓰면 IVP 성공률이 19.1%와 16.2%로 내려감. 성능 차이가 탐색 절차가 아니라 예측 모델에서 온다는 근거임.
- 학습 목표 ablation은 첫 불릿과 다른 평가 설정에서 잼. 이 설정에서 local과 global을 함께 쓴 모델의 R@1이 86.1%임. global만 쓰면 16.3%, local만 쓰면 53.4%로 내려감.

**한계**

모든 실험은 ScanNet 계열 렌더링 궤적과 ViewSuite 같은 시뮬레이션 평가이고, 실로봇 실험은 없음. 기본 설정은 정답 camera pose를 쓰며, VGGT 추정 pose로 바꾸면 R@1이 26.91%에서 24.7%로 조금 내려감. 장면은 정적이라고 가정하고, 동적 장면 확장(WTM-4D)은 움직이는 큐브가 있는 합성 탁상 장면에서만 보임. 세 개 방을 이어 도는 긴 경로에서는 처음 방에 대한 예측이 점점 내려가서 memory 용량에 기대는 한계가 있음.

**누리랩 연구와의 연결**

- 관측마다 갱신되는 장면별 memory를 pose로 질의하는 구조라서, robot memory와 active perception/NBV 연구에 바로 비교 대상이 됨. 후보 시점의 feature를 미리 예측해 고르는 방식은 다음 시점 선택에 그대로 쓸 수 있음.
- Reader의 예측과 실제 관측의 residual이 이미 계산되므로, 장면 변화나 예상과 다른 관측을 잡는 failure detection 신호로 쓸 수 있는지 확인해 볼 만함.

*대표 그림: 측정 결과가 아니라 방법 구조를 그린 그림임. Reader가 pose로 memory를 질의해 feature를 예측하고, Writer가 그 routing 가중치로 예측 residual은 Content에, pose와 depth 정보는 Address에 반영하는 흐름을 보여 줌.*

---

### 7. Kairos3.2: Steerability-Centric Scaling of World-Action Pretraining for Reliable Embodied Agents (78점)

[arXiv](https://arxiv.org/abs/2612.00978) · [PDF](https://arxiv.org/pdf/2612.00978) · [alphaXiv](https://www.alphaxiv.org/abs/2612.00978) · [코드](https://github.com/kairos-agi)

- **저자**: Shan You, Fei Wang, Wenhao Li, Ruixuan Zhang, Feng Lv, Qiming Zhang, Pu Li, Zheng Zhang 외 18명
- **분야**: World Model · robotics relevance 10/10 · 1차 스크리닝 84점
- **읽은 원문**: PDF 전문

> planner가 내리는 지시를 동작 단위부터 장기 목표까지 그대로 따르는 능력(steerability)을 사전학습 목표로 삼고, egocentric 영상 사전학습을 20만 시간으로 늘린 world-action model임. 실로봇 few-shot 과제 10개의 평균 성공률이 5만 시간 사전학습의 46.4%에서 20만 시간의 75.0%로 오름.

**무슨 문제인가**

System 2 planner가 지시를 내리고 System 1 executor가 행동으로 옮기는 계층형 robot agent에서는 executor가 지금 받은 지시를 정확히 따라야 함. 식탁 치우기를 많이 배운 모델은 잔을 그대로 두라는 새 지시를 받아도 익숙한 행동대로 잔을 치울 수 있음. 사전학습 데이터에는 episode마다 거친 과제 설명 하나만 붙어 있어서, 모델이 지시를 무시하고 장면에서 흔한 행동을 해도 loss가 줄어듦. 또 egocentric 사람 영상에는 robot action label이 없고 embodiment마다 action 표현이 달라서, 영상 속 움직임 지식을 로봇 제어로 옮기기 어려움.

**어떻게 푸나**

Kairos 3.2는 미래 영상과 action을 함께 예측하는 WAM(world-action model)으로, 이전 버전 Kairos 3.1의 구조를 확장함. 지시 이해 쪽에서는 V-JEPA 2 feature를 시간상 인접한 구간끼리 Ward clustering으로 묶어 episode를 구간 tree로 만듦. 영상마다 맞춘 threshold로 가지를 쳐서 짧은 atomic 동작부터 긴 과제까지의 구간을 남김(instruction tree). 각 구간에는 VLM이 세부 정도, 추상 수준, 물체 지칭 방식의 세 축을 두 가지씩 조합한 8가지 지시문을 붙임. 실행 쪽에서는 사전학습된 encoder를 고정한 latent action model CD-LAM으로 모든 영상에서 frame 전이마다 32차원 latent action을 뽑음. CD-LAM은 인접 frame 사이의 움직임에 따른 시각 변화를 재구성 bottleneck으로 요약하는 모델임. 손 복원이나 로봇 궤적이 있는 구간은 OmniUAS(사람 손·몸과 여러 로봇의 관절·말단 자세를 고정 slot에 담는 256차원 공통 action 공간)로 실제 action을 적음. Latent2Real Action DiT는 두 action stream이 attention을 공유하고 FFN만 따로 두며, Video DiT가 한 번에 예측한 미래 영상 정보를 받아 두 action을 함께 denoising함. 입력은 관측과 현재 지시(선택적으로 사람 시연 영상)이고, 출력은 미래 영상과 대상 embodiment의 action임. 추가로 후보 action의 결과 영상을 예측하는 action-conditioned world model을 만들고, 고정된 과제 완료 평가기가 그 영상을 채점해 실행 전에 action을 고름.

**결과**

- 실로봇 few-shot 과제 10개(조작 8개, 이동 조작 2개)의 평균 성공률이 사전학습 5만 시간에서 46.4%, 20만 시간에서 75.0%로 오름. latent action 없이 실제 action(OmniUAS)으로만 사전학습한 real-only 변형은 같은 5만·20만 시간에서 28.8%와 50.0%임. latent action만 쓴 latent-only 변형은 그림 1에서 0%로 표시됨.
- 실로봇에서 subtask 지시를 순서대로 내리는 평가의 전체 과제 완수율은 46.7%에서 63.3%로 오르고, 정규화한 과제 진행률은 51.7%에서 71.1%로 오름(5만 시간 대비 20만 시간).
- 하나의 checkpoint로 여러 benchmark를 푸는 설정에서 RoboCasa50(주방 조작 시뮬레이션 과제 50개) 83.1%로 benchmark 전용 모델을 모두 넘음. 필요할 때만 개입하는 planner agent인 JiL(Judgment-in-the-Loop)과 결합함. JiL은 episode당 평균 1.09회 호출되고 전체 episode의 23.6%에서 개입함. 이때 LIBERO-Plus 96.5%(기존 최고 93.3%), RoboTwin 2.0 90.6%(89.6%), RoboCasa50 84.2%(82.5%)임.
- action-conditioned world model은 WorldFailBench(실패 예측 benchmark)의 지표 6개에서 모두 1위임. 이 모델로 후보 action을 고르면 policy 가중치 갱신 없이 RoboTwin 2.0 agent 성공률이 90.6%에서 91.3%로 오름.

**한계**

제공된 원문 텍스트에서 실험 표가 있는 중간 부분이 빠져 있어, 실로봇 과제별 시행 횟수와 benchmark별 세부 수치는 확인 불가임. benchmark에서 기존 최고값 대비 향상은 1.0~3.2퍼센트포인트이고 agent 개입을 포함한 값이며, world model 기반 선택의 향상은 0.7퍼센트포인트임. instruction tree의 효과는 ablation에서 closed-loop agent 성공률 1.3퍼센트포인트로 작고, 지시를 바꾸는 상황에서 steerability를 직접 잰 비교는 본문에서 확인 불가임. 코드 주소는 개별 저장소가 아니라 GitHub 조직 주소(kairos-agi)만 적혀 있고, 20만 시간 데이터 공개 여부는 확인 불가임.

**누리랩 연구와의 연결**

- 성공과 실패 결과를 모두 예측하는 action-conditioned world model로 후보 action을 실행 전에 거르는 구조는 test-time optimization과 failure detection 연구의 비교 대상임. WorldFailBench도 실패 예측 평가 도구로 쓸 수 있음.
- 한 episode를 여러 시간 단위의 지시로 쪼개는 instruction tree는 VLA를 planner 재지시나 language feedback으로 조정하는 연구에서 데이터 구축 방식으로 참고할 수 있음.

*대표 그림: 위쪽은 측정 결과가 아니라 방법 구조를 그린 개념도임. instruction tree, planner와 executor로 이루어진 agent 구조, Video DiT와 Latent2Real Action DiT를 다시 MoT로 묶은 중첩 구조(MoT-in-MoT)를 그림. 아래쪽은 측정 결과로, 사전학습을 5만 시간에서 20만 시간으로 늘릴 때 open-loop action error가 0.146에서 0.119로 내려가고 실로봇 G1의 few-shot 성공률이 46%에서 75%로 오르는 곡선과 benchmark 비교 막대를 보여 줌.*

---

### 8. ReViSE: From Expert Intervention to Corrective Visual Supervision for Iterative Policy Improvement (78점)

[arXiv](https://arxiv.org/abs/2612.01887) · [PDF](https://arxiv.org/pdf/2612.01887) · [alphaXiv](https://www.alphaxiv.org/abs/2612.01887) · [프로젝트 페이지](http://ursulalujun.github.io/ReViSE-Homepage/)

- **저자**: Xiaoya Lu, Zhichao Wu, Sukai Wang, Zeren Chen, Wenyuan Xie, Feng Han, Runkun Ju, Xiaowei Cai 외 6명
- **분야**: VLA · robotics relevance 9/10 · 1차 스크리닝 74점
- **읽은 원문**: PDF 전문

> VLA가 실패한 rollout을 frontier VLM이 진단하고, 무엇을 잡고 어떻게 다가가 어떻게 다룰지를 VQA로 만들어 action 학습과 함께 co-training함. 교정 궤적 없이도 LIBERO-PRO task perturbation 성공률을 3회 반복 후 12.70%에서 53.30%로 올림.

**무슨 문제인가**

pretrained VLA를 새 환경에 맞추는 self-improvement 방법은 policy가 직접 모은 rollout으로 학습함. 성공 rollout만 쓰는 rejection sampling fine-tuning(RFT)은 policy가 거의 성공하지 못하는 어려운 과제에서 배울 데이터가 없음. sparse reward를 쓰는 RL도 반복되는 실패를 어떻게 고칠지 알려 주지 못해 성능이 정체됨. DAgger처럼 전문가가 action을 고쳐 주거나 GPT 계열 모델에 7D end-effector pose를 반복 질의해 궤적을 고치는 방법은 사람 비용이나 token 비용이 큼.

**어떻게 푸나**

ReViSE(Reflective Visual Supervision for Embodied Policies)는 rollout 수집, 실패 기반 annotation, joint training을 반복함. 먼저 현재 policy로 rollout을 모으고, frontier VLM(GPT-6.1 Sol)이 head camera 프레임 4장과 마지막 프레임을 보고 성공 여부와 실패 유형을 판정함. 실패 유형은 엉뚱한 목표를 따른 goal mismatch와 목표는 맞지만 실행에 실패한 execution failure 두 가지임. 다음으로 VLM annotator가 진단에 맞춰 세 질문 중 필요한 것을 골라 원래 instruction 기준의 교정 VQA를 만듦. 세 질문은 무엇을 잡을지(bounding box), 어떻게 다가갈지(이미지 평면 waypoint), 어떻게 다룰지(접촉점, 2D 이동 방향, gripper open/close 상태)임. 답마다 숫자 형식과 자연어 형식을 짝으로 만들고, 같은 VLM이 filter로서 이미지에 근거한 답만 남김. 실패 rollout 중 다른 행동을 분명히 끝낸 것은 그 행동을 설명하는 instruction으로 바꿔(hindsight relabeling) action 데이터에 넣음. 마지막으로 성공·relabel 궤적의 flow-matching action loss와 교정 VQA의 token 예측 loss를 공유 backbone에서 함께 학습하고, inference 때는 VQA 답을 생성하지 않고 action만 냄.

**결과**

- LIBERO-PRO(LIBERO 과제에 위치·외형·언어·과제·환경 perturbation을 건 robustness 평가)의 task perturbation 성공률이 Qwen3.5-VLA로 3회 반복 후 53.30%임. 같은 rollout 예산의 가장 강한 baseline인 PLD는 44.90%, RFT는 40.85%, GRPO는 27.50%임. PLD는 과제별 residual RL 전문가로 실패 복구 궤적을 만들어 generalist에 distill하는 방법임. π0.5 backbone에서도 36.75%로 PLD보다 5.60퍼센트포인트 높음.
- 같은 조건에서 VLM이 궤적을 직접 고치는 GPT-Intervention은 59.05%로 더 높음. 추가 token은 GPT-Intervention이 76.14M, ReViSE가 9.89M으로, ReViSE는 87.0% 적은 token으로 성공률의 90.3%를 얻음.
- 첫 반복 ablation에서 교정 VQA를 빼면 평균 성공률이 position perturbation에서 6.80퍼센트포인트, task perturbation에서 5.30퍼센트포인트 내림. 같은 실패 이미지에 일반 captioning VQA를 쓰면 ReViSE보다 position에서 4.80퍼센트포인트, task에서 4.35퍼센트포인트 낮음. hindsight relabeling을 빼면 position에서 0.65퍼센트포인트, task에서 0.60퍼센트포인트만 내림.
- AGIBOT G2 실로봇의 소매점 과제 4개(진열대 집기 3종, 고리에 걸기) 162회에서 3회 반복 후 성공률이 ReViSE 51.85%, RFT 40.12%, 초기 policy 26.54%임. 같은 브랜드 제품 중 지정 제품 집기에서는 instruction-following rate가 RFT 47.92%에서 77.08%로 오름.

**한계**

교정 VQA는 2D 이미지 평면 정보뿐이라 depth나 6D pose 같은 3D 동작 제약을 직접 주지 못한다고 저자가 밝힘. 진단·annotation·filter·relabel 모두 상용 frontier VLM 한 종류에 기대고, 그 판단의 정확도는 따로 측정하지 않음. 실로봇은 한 로봇의 소매점 과제 4개이며 고리 걸기 과제는 18회뿐이고, ablation은 첫 반복과 Qwen3.5-VLA에서만 함.

**누리랩 연구와의 연결**

- failure diagnosis 결과를 recovery 행동이 아니라 학습 신호(교정 VQA)로 바꾸는 경로를 보임. failure detection/recovery 연구에서 진단 정확도가 policy 개선에 얼마나 이어지는지 따지는 비교 대상으로 쓸 수 있음.
- language feedback 기반 VLA 학습에서 교정 궤적 없이 교정 VQA 감독만 더해도 행동이 바뀐다는 근거임. 실패 유형별로 target·approach·interaction을 나눈 annotation 설계는 manipulation 실패 분류 체계로 바로 가져다 쓸 수 있음.

*대표 그림: pilot study의 attention map으로, 같은 브랜드 감자칩 6종이 놓인 진열대에서 두 instruction(1번 토마토 맛, 6번 braised pork 맛)에 대한 backbone attention을 겹쳐 그림. 성공 궤적만 쓴 Self-Training은 두 instruction 모두 5번 제품에 attention이 몰리고, VQA Co-Training은 지시된 1번과 6번 제품에 attention이 모임.*

---

### 9. A Policy That Has Never Seen Its Robot: Action Fields for Visuomotor Imitation (76점)

[arXiv](https://arxiv.org/abs/2612.01430) · [PDF](https://arxiv.org/pdf/2612.01430) · [alphaXiv](https://www.alphaxiv.org/abs/2612.01430)

- **저자**: Qilin Zhong, Xuji Zhang, Zichen Zhang, Jian Di, Kun Li, Zerui Li, Wenjun Lv
- **분야**: Manipulation · robotics relevance 10/10 · 1차 스크리닝 72점
- **학회**: ICRA·IROS·RA-L 계열 양식 (추정) · 근거: IEEE 2단 양식, 8쪽
- **읽은 원문**: PDF 전문

> policy 입력에서 팔과 gripper를 모두 지우고, 탁자 위 모든 칸마다 action chunk를 예측한 뒤 gripper가 있는 칸의 것만 실행하게 함. 한 로봇으로만 학습한 policy가 다른 팔·다른 gripper의 실로봇에서 원래 성공률의 84~100%를 유지함.

**무슨 문제인가**

Diffusion Policy 같은 visuomotor policy는 시연을 모은 로봇에 묶여 있어서, 팔이나 gripper를 바꾸면 성공률이 크게 내려감. 기존 cross-embodiment 방법은 관측에서 로봇을 지우되 원래 로봇을 다시 그려 넣거나(Mirage) 실제 gripper만 남겨 둠(ARRO, Adapt3R). 로봇을 완전히 지우지 못하는 이유는 로봇과 물체 사이의 거리·접근 방향 같은 관계를 관측이 전달해야 하기 때문임. 그래서 gripper가 바뀌면 입력 자체가 바뀌고 성능이 내려감.

**어떻게 푸나**

AFP(Action Field Policy)는 로봇과 장면의 관계를 입력이 아니라 출력을 읽는 위치로 표현함. 먼저 두 대의 RGB-D 카메라 영상에서 로봇 모델·관절각·calibration으로 팔과 gripper의 점을 지움. 남은 점은 위에서 내려다본 128×128 heightmap(칸당 5mm)으로 합침. 팔에 가려진 칸은 표시 없이 이전 값(scene memory)으로 채워서 로봇 윤곽이 남지 않게 함. gripper 높이·yaw·접근축·직전 open/close 명령은 모든 칸이 공유하는 스칼라 6개로 따로 넣음. 좌표 채널이 없는 fully convolutional U-Net이 heightmap 전체에서 feature field를 만들고, gripper가 있는 칸에서 읽은 feature로 diffusion head가 16-step action chunk를 생성함. action은 chunk 시작점 기준 offset이라 절대 위치를 담지 않고, 각 로봇의 자체 controller가 실행함. 학습 loss는 gripper 칸에서만 주지만 모든 칸이 같은 convolution 가중치를 쓰므로 학습된 내용이 탁자 전체에 적용됨.

**결과**

- robosuite의 MimicGen 조작 과제 5개(Square, Stack, Coffee, Threading, Three Piece Assembly)를 씀. Panda+Robotiq 2F-85 한 대로 학습하고, 팔 3종×gripper 3종 조합 9개에서 zero-shot으로 평가함. 원래 성공률 대비 유지 비율이 AFP는 86~100%, 과제별 최고 baseline은 52~94%임.
- gripper를 바꾸는 조건에서 차이가 가장 큼. Coffee에서 baseline 4개(Mirage, ARRO, Adapt3R, Vanilla DP)는 원래 로봇에서 89% 이상 성공하지만 새 gripper에서는 모두 38% 이하로 내려감. AFP의 Coffee 성공률은 새 gripper인 Panda gripper에서 86%, Rethink gripper에서 64%임.
- ablation에서 gripper 위치 칸 readout을 위치 입력으로 바꾸면 Coffee 성공률이 22% 이하로 내려감(AFP 64~95%). heightmap에 gripper 채널을 다시 넣으면 새 gripper인 Panda gripper와 Rethink gripper에서 Coffee 성공률이 각각 52%와 56%로 내려감.
- 실로봇에서 xArm7으로만 시연 100개씩 모아 학습하고, 다른 실험실의 Dobot CR5A+LMG-90 gripper에서 과제 4개를 각 50회 평가함. Dobot에서 AFP 성공률은 62~96%이며, 이는 xArm7에서의 원래 성공률 대비 84~100% 수준임. 가장 나은 baseline인 Mirage의 Dobot 성공률은 24~80%임.

**한계**

관측이 칸마다 가장 높은 점만 기록하는 top-down 격자라서 선반 아래나 수직면 같은 구조는 표현하지 못하고, 실험은 탁자 위 조작에 한정됨. 로봇 지우기에는 정확한 camera calibration, 로봇 모델, RGB-D가 필요함. 실로봇에서는 카메라를 옮겨 원래 로봇 기준 자세에 맞췄으므로 시점 변화에 대한 강건성은 보이지 않음. parallel gripper만 다루며, 같은 end-effector 움직임을 낼 수 있다는 가정이 성립하지 않는 suction이나 다지 손은 범위 밖임. 원문에서 코드 공개 주소는 확인 불가함.

**누리랩 연구와의 연결**

- manipulation policy에서 로봇 외형을 입력에서 빼고 출력 읽는 위치로 관계를 표현하는 설계는, 연구실 로봇 간 시연 재사용과 cross-embodiment 실험에 바로 비교 대상으로 쓸 수 있음.
- 탁자 전체에 대한 action field는 gripper가 다른 칸에 있었다면 무엇을 할지를 함께 주므로, counterfactual reasoning이나 failure recovery에서 다른 위치의 행동을 조회하는 도구로 확장해 볼 수 있음.

*대표 그림: 측정 결과가 아니라 AFP의 방법 구조를 그린 그림임. 로봇을 지운 heightmap에서 U-Net이 feature field를 만들고 gripper 칸에서 읽어 diffusion head로 action chunk를 내는 흐름이 보임. 오른쪽에는 탁자 전체에 그린 action field 화살표가 블록 쪽으로 모이는 모습이 있음.*

---

### 10. MIKU: Training-Free Adaptation of Vision-Language-Action Models via Retrieval-Augmented Flow Steering (74점)

[arXiv](https://arxiv.org/abs/2612.00519) · [PDF](https://arxiv.org/pdf/2612.00519) · [alphaXiv](https://www.alphaxiv.org/abs/2612.00519)

- **저자**: Kaneyoshi Hiratsuka, Satoshi Yamamori, Jun Morimoto
- **분야**: VLA · robotics relevance 10/10 · 1차 스크리닝 75점
- **학회**: ICRA·IROS·RA-L 계열 양식 (추정) · 근거: IEEE 2단 양식, 12쪽
- **읽은 원문**: PDF 전문

> flow-matching VLA에 사람이 준 방향 교정을 latent key와 함께 저장해 두고, 비슷한 상태가 다시 오면 sampling noise에 같은 방향을 다시 써 넣는 training-free memory를 제안함. 교정한 episode 하나만으로 LIBERO-plus 6개 과제 평균 성공률이 24%에서 68%로 오름.

**무슨 문제인가**

π0.5 같은 VLA는 카메라 위치, 로봇 초기 자세, 지시문 표현이 조금만 바뀌어도 실패함. flow-matching VLA에서는 Flow Control처럼 사람이 키보드로 준 이동 방향을 sampling noise에 써 넣어, 가중치를 바꾸지 않고 그 자리에서 교정할 수 있음. 그러나 이런 교정은 준 그 순간에만 작용하고, 다음 episode에 남기려면 교정 episode로 fine-tuning해야 함. 학습이 끝날 때까지 로봇은 방금 교정받은 실패를 되풀이하고, 교정 궤적 몇 개로 학습하면 overfitting이 생김.

**어떻게 푸나**

MIKU(Memorizing Interventions for Knowledge Utilization)는 policy를 고정하고 교정 memory만 붙임. policy는 10 step마다 action chunk를 새로 만들고, 이 시점을 replan이라 함. 사람이 교정한 episode에서 방향을 준 replan마다, 그때 상태의 key와 단위 방향 벡터 u를 쌍으로 저장함. key는 policy의 VLM backbone 8번째 layer에서 image token hidden state를 카메라마다 4×4 grid로 평균 pooling하고 중심화·L2 정규화한 값임. 새 episode의 매 replan에서 지금 key와 가장 가까운 저장 key를 cosine distance로 찾음. 그 거리가 반경 τ 안이면 저장된 방향을 Flow Control로 noise에 다시 씀: 앞 10개 action의 translation 성분을 1.5u로 덮고 rotation 성분은 0으로 둠. τ는 교정 episode의 모든 replan key 사이에서 가장 먼 nearest-neighbor 거리로 정하므로 따로 조정하지 않음. recall이 없는 episode는 같은 noise seed에서 frozen policy와 똑같이 움직이므로, 성공률 차이를 recall 비율과 recall이 일어난 episode 안의 이득으로 나눠 볼 수 있음.

**결과**

- LIBERO-plus(LIBERO 과제에 카메라 이동, 초기 자세 변경, 이미지 noise, 지시문 바꿔 쓰기 같은 교란을 준 benchmark) 6개 과제에서, 과제당 처음 보는 초기 상태 20개를 5회씩 평가함. 교정 episode 1개로 평균 성공률이 frozen π0.5의 24%에서 68%로 오름. 6개 중 5개 과제에서 유의함. 이미지에 sensor noise를 준 책 옮기기 과제 Noise-book에서만 35%로 frozen π0.5의 36%와 비슷함.
- recall 규칙은 그대로 두고 방향만 무작위로 바꾸면 평균 성공률이 교정 1개에서 29%, 10개에서 31%에 그침. MIKU는 68%와 77%임.
- LoRA fine-tuning과 비교함. 교정 1개에서 early stopping fine-tuning은 58%, 5,000 step fine-tuning은 66%, MIKU는 68%임. 교정 10개에서는 MIKU 77%, early stopping 74%, 5,000 step 84%로 5,000 step fine-tuning이 앞섬.
- 같은 교정 10개를 memory로 쓴 Retrieve-then-Steer는 공개 threshold(cosine 0.9992)에서는 한 번도 검색하지 못해 24%에 머묾. threshold를 낮추면 32%이고, MIKU는 6개 과제 모두에서 이보다 높음.

**한계**

모든 결과는 시뮬레이션의 π0.5 한 모델, LIBERO-plus 과제 6개, 교정자 1명에서 나왔고, 실로봇(UR5e)과 SmolVLA 실험은 계획으로만 적혀 있음. 교정을 5개에서 10개로 늘리면 3개 과제에서 성공률이 내려갔고, fine-tuning한 policy 위에 MIKU를 얹으면 Robot-bowl에서 92%에서 25%로 내려감. 교정은 translation 방향만 담으며, recall 반경 규칙은 같은 과제에서 다른 규칙을 먼저 시험해 본 뒤 정해졌음.

**누리랩 연구와의 연결**

- 사람 교정을 가중치가 아니라 (latent key, 방향) 기록으로 보관하는 robot memory 설계임. failure recovery에서 교정을 test-time steering으로 바로 재사용하는 baseline으로 쓸 수 있음.
- key로 VLA 실패 detector SAFE가 입력으로 쓰는 action expert hidden state를 쓰면, 교정 10개 조건 평균 성공률이 55%로 backbone layer 8의 77%보다 낮음. failure detection에 좋은 feature와 상태 검색에 좋은 feature가 다를 수 있다는 근거로 참고됨.

*대표 그림: Camera-butter 과제의 한 초기 상태에서 memory 없는 rollout과 MIKU rollout을 같은 시작 상태와 noise로 비교한 결과 그림임. 왼쪽은 latent key의 PCA 궤적과 memory key(별), recall 지점을 보이고, 오른쪽은 step 0~164 frame에서 MIKU가 step 41과 123에 recall해 화살표 방향으로 움직이는 모습을 보임.*

---

### 11. Regularized Online Residual RL for High-Dimensional Action Chunks (74점)

[arXiv](https://arxiv.org/abs/2612.01035) · [PDF](https://arxiv.org/pdf/2612.01035) · [alphaXiv](https://www.alphaxiv.org/abs/2612.01035) (요약 있음)

- **저자**: Minsung Yoon, Yonghoon Dong, Seonil Son, Seongmin Lee, Jeongwon Pyo, Sung-Eui Yoon
- **분야**: RL · robotics relevance 10/10 · 1차 스크리닝 72점
- **학회**: IEEE 학술지 계열 양식 (추정) · 근거: IEEE 2단 양식, 18쪽
- **읽은 원문**: PDF 전문

> 고정된 VLA가 낸 action chunk에 작은 보정만 더하는 residual RL에 critic 과대추정을 막는 정규화 네 가지와 비동기 학습 시스템을 붙임. 3시간 예산 안에 DexJoCo 6개 과제 모두에서 behavior cloning(BC) policy보다 성공률이 오르고, 실제 양팔 주전자 조립 성공률은 33.3%에서 80.0%로 오름.

**무슨 문제인가**

GR00T 같은 VLA는 demonstration을 따라 배우므로 데이터가 덮지 못한 정밀 동작에서 자주 실패함. VLA 전체를 RL로 fine-tuning하면 계산이 커서, VLA를 고정하고 작은 residual network로 행동만 보정하는 residual RL이 대안으로 쓰임. 보정을 action chunk 단위로 하면 행동 공간 차원이 chunk 길이 H와 한 step 행동 차원 d의 곱이 됨. 예를 들어 양팔 Panda와 Allegro 손 조합은 12×44 = 528차원임. 적은 online 데이터로는 이 공간을 거의 덮지 못하므로 critic이 데이터 밖 행동의 Q값을 크게 잡고, actor가 그 Q값을 따라가 원래 policy보다 나빠질 수 있음. 여기에 VLA 추론과 데이터 수집이 느려 정해진 시간 안에 할 수 있는 학습량도 적음.

**어떻게 푸나**

RRL-AC(Regularized Residual Learning for Action Chunks)는 VLA를 고정하고 residual network만 학습함. residual network는 VLA의 VLM token을 평균한 feature, 고유감각 encoding, VLA가 낸 base chunk를 입력으로 받아 크기가 제한된 보정량을 출력하고, 이를 base chunk에 더해 실행함. critic 쪽에서는 다음 상태의 값을 다음 policy 행동의 Q로 구하지 않고 별도 V network로 구해(in-sample bootstrapping) 데이터 밖 행동의 값이 전파되지 않게 함. 또 policy 행동의 Q가 기록된 행동의 Q보다 margin 이상 높으면 hinge penalty를 줌. actor 쪽에서는 고정된 random prior를 더한 Q ensemble을 쓰고, ensemble 평균에서 표준편차를 뺀 값을 최대화해 critic 의견이 갈리는 방향으로는 덜 움직이게 함. 마지막으로 base chunk로부터의 평균 이동량에 예산 ϵ을 두고, 이동량이 예산을 넘으면 penalty 계수를 키우고 밑돌면 줄임. 시스템 쪽에서는 수집, 데이터 준비, 학습, 배포를 비동기로 돌림. VLA feature와 base chunk는 한 번만 계산해 replay buffer에 저장하고, actor 서버에는 residual 가중치만 보냄.

**결과**

- DexJoCo(Panda와 Allegro 손으로 하는 dexterous 조작 시뮬레이션 과제 모음) 6개 과제에서 같은 GR00T N1.6 BC policy로 시작해 3시간, 수집기 8개로 학습함. RRL-AC는 6개 과제 모두에서 BC보다 성공률이 오름. 예를 들어 Click Mouse는 31.3%에서 95.0%로, 528차원인 Hanoi는 21.0%에서 47.0%로 오름(과제·방법당 300 episode).
- 비교한 RL fine-tuning baseline은 4개임. EXPO-FT는 Q값으로 chunk를 고쳐 고르고, QC-FQL은 flow로 정규화한 one-step chunk actor를 씀. DSRL-NA는 diffusion policy의 latent noise를 바꾸고, RL Token은 고정된 VLA 제안에 묶인 작은 chunk actor를 학습함. 네 방법은 같은 조건에서 일부 과제에서만 오르고 여러 과제에서 BC 근처에 머물거나 크게 내려감. baseline별 수치는 그림에만 있고 본문에서 확인 불가함.
- Microwave에서 H를 4, 8, 12, 16(176~704차원)으로 바꿨을 때 RRL-AC는 BC보다 각각 13.0, 9.3, 12.7, 10.0퍼센트포인트 높음. RL Token은 모든 H에서 BC보다 낮고 H=16에서 2.0%로 내려감.
- 실제 OpenArm 두 대와 Tesollo 다섯 손가락 손으로 580차원 chunk를 쓰는 주전자 조립 과제에서 약 150분, 200 episode를 online 학습함. 조립 성공률이 BC의 33.3%(10/30)에서 80.0%(24/30)로 오름.

**한계**

개선 폭이 정규화 때문인지 비동기 시스템 때문인지는 ablation으로 일부만 가름되고, 정규화 요소의 효과도 3개 과제에서만 확인됨. residual 보정은 base chunk 근처로 묶이므로 BC가 거의 못 하는 과제나 크게 다른 동작이 필요한 경우는 보이지 않음. 실로봇은 과제 하나의 조립 단계만, 방법당 30회 평가했고 붓기 단계는 학습·평가 대상이 아님.

**누리랩 연구와의 연결**

- 고정된 VLA 위에 residual RL로 실패가 잦은 정밀 단계만 고치는 구조라 VLA test-time adaptation과 failure recovery 연구의 baseline으로 쓸 수 있음.
- 정규화 요소를 뺀 ablation 변형에서 Q값 추정은 오르는데 성공률은 오르지 않는 learning dynamics 분석은 critic을 실패 감지 신호로 쓸 때 얼마나 믿을 수 있는지 판단하는 자료가 됨.

*대표 그림: 실로봇 실험 구성을 찍은 사진임. 양팔 OpenArm에 Tesollo DG-5F-S 손과 머리 위치의 ZED Mini 카메라가 달려 있고, 아래 세 장은 거름망 넣기, 뚜껑 덮기, 붓기 순서의 장면을 보여 줌.*

*영상: [주전자 조립 과제에서 RRL-AC와 BC policy의 실행을 비교한 영상임.](https://blog-media.assets.alphaxiv.org/videos/01a2350d-c072-77fd-ac63-8072d5abebb4/e72fe417-e29c-490e-a76a-7ee52220aa39) (alphaXiv 요약에서 가져옴)*

---

### 12. GSWAM: A Unified Gaussian World Action Model for Robotic Manipulation (74점)

[arXiv](https://arxiv.org/abs/2612.01342) · [PDF](https://arxiv.org/pdf/2612.01342) · [alphaXiv](https://www.alphaxiv.org/abs/2612.01342) · [프로젝트 페이지](https://xyz1206.github.io/GSWAM/)

- **저자**: Chengzhi Zhao, Hongbo Duan, Yueyang Weng, Xiaopeng Zhang, Yongjin Mu, Bin Qian, Yanjie Li
- **분야**: World Model · robotics relevance 10/10 · 1차 스크리닝 72점
- **학회**: CoRL 2026 채택 · 근거: 1쪽에 "10th Conference on Robot Learning (CoRL 2026)"
- **읽은 원문**: PDF 전문

> 미래 장면과 로봇 행동을 함께 생성하는 world action model을 2D 이미지가 아니라 3D Gaussian Splatting(3DGS) latent 공간에서 학습함. LIBERO 4개 suite 평균 성공률 85.4%로, 같은 입력 시점을 쓴 2D 이미지 기반 WAM인 UWM의 77.3%보다 높음.

**무슨 문제인가**

World action model(WAM)은 미래 관측과 행동을 함께 예측해 행동이 장면을 어떻게 바꾸는지 학습하는 policy임. 기존 WAM 대부분은 2D 이미지나 video 공간에서 미래를 생성하므로 물체 위치 같은 3D 관계를 직접 표현하지 못함. 그래서 시점마다 예측한 미래 장면이 서로 다른 행동 방향을 가리킬 수 있음. 반대로 3D world model은 미래 3D 상태는 예측하지만 행동을 같은 모델에서 직접 만들지 못하고, raw 3DGS는 순서 없는 Gaussian 집합이라 diffusion으로 생성하기 어려움.

**어떻게 푸나**

GSWAM(Gaussian World Action Model)은 먼저 여러 시점의 RGB-D 관측을 feed-forward 3DGS 복원 모델(Splatt3R)에 넣어, 픽셀마다 Gaussian 하나를 담은 시점별 격자를 만듦. GSVAE(3DGS용 variational autoencoder)는 이 격자를 patch 단위 latent로 압축하고, patch 안 전경 Gaussian의 3D 중심을 그 latent의 3D anchor로 붙임. GSVAE 학습에는 격자 복원 loss, 새 시점 렌더링 loss, 그리고 서로 다른 시점에서 같은 3D 점에 해당하는 latent를 가깝게 만드는 cross-view 일관성 loss를 씀. 행동 token에는 end-effector 위치를 anchor로 붙여 장면 token과 같은 3D 좌표계에 놓음. Diffusion transformer는 두 token 사이 attention을 3D anchor의 상대 변위로 조건화해, end-effector 주변 장면 변화에 주목하게 함. 학습은 flow matching으로 하며 장면과 행동에 서로 다른 flow timestep과 별도 AdaLN(timestep으로 조절되는 layer normalization)을 줌. 그래서 추론 때 둘을 함께 생성하는 WAM 모드와, 행동을 고정하고 미래 3DGS 장면만 예측하는 WM 모드를 모두 쓸 수 있음.

**결과**

- LIBERO(시뮬레이션 언어 지시 조작 과제 4개 suite)에서 평균 성공률 85.4%임. 같은 3개 외부 시점과 wrist 시점으로 저자가 다시 돌린 2D WAM UWM은 77.3%임. Long suite에서는 67.2% 대 59.4%임.
- RLBench(시뮬레이션 조작 과제 모음) 10개 과제 단일 시점에서 평균 65.7%임. 같은 3DGS 기반인 DP4의 51.6%보다 14.1퍼센트포인트, ManiGaussian의 44.8%보다 20.9퍼센트포인트 높음. 다만 baseline 수치는 원 논문 인용값임.
- 실로봇 5개 과제(과제당 서로 다른 초기 배치 50회)에서 평균 성공률 61.6%임. UWM은 50.8%, Diffusion Policy는 37.2%이며 5개 과제 모두에서 GSWAM이 가장 높음.
- 행동 조건부 미래 장면 예측의 RLBench 렌더링 깊이 오차(Depth L1)는 GSWAM 3.82cm, ManiGaussian 7.09cm임. ablation에서 3D anchor 위치 encoding과 상대 attention을 함께 빼면 LIBERO 평균이 85.4%에서 69.2%로 내림.

**한계**

GSWAM은 RGB-D와 camera calibration을 쓰지만 OpenVLA 등 LIBERO baseline 다수는 단일 RGB 입력의 인용값이라 조건이 다름. GSWAM을 단일 외부 RGB로 돌리면 LIBERO 79.8%로 WorldVLA의 79.1%와 거의 같음. 실세계 미래 장면 예측의 LPIPS는 UWM 0.34보다 나쁜 0.36이고, 추론 한 번에 A100에서 약 634ms가 듦. 코드 공개 여부는 본문에서 확인 불가함.

**누리랩 연구와의 연결**

- 물체 단위가 아닌 patch 단위 3DGS latent를 world model과 VLA policy의 공통 표현으로 쓴 사례임. 3DGS 기반 world model로 행동 결과를 예측해 failure detection이나 test-time planning에 쓰는 연구의 비교 대상이 됨.
- WM 모드로 후보 행동마다 미래 3D 장면을 생성할 수 있으므로, 행동 후보를 3D에서 비교하는 counterfactual reasoning 실험의 출발점으로 쓸 수 있음.

*대표 그림: 측정 결과가 아니라 방법 구조를 그린 개념도임. 왼쪽은 시점마다 2D token으로 미래를 예측하는 기존 WAM이 두 시점에서 서로 반대 방향 행동을 가리키는 예를, 오른쪽은 다시점 관측을 3D Gaussian latent로 바꿔 장면과 행동을 함께 예측하는 GSWAM 흐름을 보여 줌.*

---

### 13. GESTO: Can Robot Policies Act on What We Mean, Not Just What We Say? (72점)

[arXiv](https://arxiv.org/abs/2612.01063) · [PDF](https://arxiv.org/pdf/2612.01063) · [alphaXiv](https://www.alphaxiv.org/abs/2612.01063)

- **저자**: Zichen Wei, Rihong Yan, Ping Zhang, Wulong Liu, Tingyu Ye, Fang Li, Shuai Tao, Yuzheng Zhuang
- **분야**: VLA · robotics relevance 9/10 · 1차 스크리닝 76점
- **읽은 원문**: PDF 전문

> "이것을 저기에"처럼 말과 손짓을 함께 주는 지시를 VLA policy가 따를 수 있는지 재는 시뮬레이션 benchmark GESTO를 만듦. 정책 8개의 범주별 성공률은 최고 18.5%에 그쳤고, π0.5에 손짓 keyframe 3장을 붙이자 진단 과제 9개의 전체 episode 중 올바른 답을 고른 비율이 25.6%에서 86.5%로 오름.

**무슨 문제인가**

사람은 "이걸 저기 둬"처럼 말하고 어느 물체인지, 어떤 순서인지, 얼마나 여는지는 손짓으로 알려 줌. 손은 로봇이 움직이기 전에 화면에서 빠지므로, policy는 손짓의 내용을 실행 때까지 들고 있어야 함. 그런데 대부분의 VLA는 가장 최근 관측만 입력으로 받음. 기존 manipulation benchmark는 과제를 말로 다 적어 주므로 이 약점이 드러나지 않음. 손짓을 쓰는 VLA 연구들은 각자 실로봇 과제로만 평가해서 같은 조건에서 비교할 수 없었음.

**어떻게 푸나**

GESTO는 RoboTwin 2.0의 Aloha-AgileX 양팔 로봇 시뮬레이션에서 과제 27개를 만듦. 과제는 어느 물체인지(C1), 여러 단계에 걸친 순서(C2), 물체 집합이나 동작 크기·방향 같은 제약(C3)의 세 범주로 9개씩 나뉨. 렌더링한 3D 손 모델(MANO)이 10종의 손짓을 하고 실행 24 frame 전에 모든 카메라에서 사라짐. 지시문은 답과 상관없이 과제마다 똑같고, 답은 미리 정한 일정에 따라 고르게 배정됨. 장면은 scripted expert가 같은 시작 상태에서 확인 대상인 답을 모두 수행할 수 있을 때만 채택함(counterfactual scene acceptance). 그래서 장면만 보고 답을 맞히는 shortcut이 생기지 않음. 진단 과제 9개에서는 실행 궤적에서 어떤 답을 골랐는지 검출하는 detector를 두어, 답 선택과 실행 성공을 따로 잼.

**결과**

- 과제 27개(과제당 평가 120회)에서 정책 8개 중 가장 높은 π0.5의 범주별 성공률은 C1 18.5%, C2 13.1%, C3 17.6%임. 나머지 7개 정책은 어느 범주에서도 11.1%를 넘지 못함.
- 진단 과제 9개에서 기본 입력의 π0.5는 답을 검출한 경우 중 정답 비율이 30.3%로 우연 수준 32.4%와 비슷함. 손짓 장면 keyframe 3장을 추가 입력으로 주면 이 값이 94.8%가 됨. 전체 episode 기준으로 올바른 답을 고른 비율은 25.6%에서 86.5%이고, 과제 성공률은 18.1%에서 70.9%로 오름.
- 같은 수의 손 없는 frame을 넣은 대조군은 신뢰할 만한 이득이 없음. 답을 말로 적어 준 조건의 정답 비율은 89.2%임. 진단 과제 9개 중 6개에서 keyframe 조건과 이 조건의 정답 비율 차이가 10퍼센트포인트 이내라 동등으로 판정됨.
- 같은 장면에서 손짓만 다른 답으로 바꿔 렌더링하면 keyframe을 받도록 fine-tuning한 같은 π0.5 checkpoint가 540회 중 468회(86.7%) 새 답을 고름. 기억 모듈이 있는 Mem-0은 3개 과제에서 성공률 1.7%에 그침.

**한계**

모든 실험은 렌더링된 손을 쓰는 시뮬레이션이며, 실제 사람 손짓이나 실로봇 실험은 없음. keyframe 3장은 손짓 시점을 아는 상태에서 잘라 넣은 것이라, policy가 스스로 손짓을 기억하는 방법을 보인 것은 아님. π0.5는 과제마다 따로 fine-tuning했고, 손 등장 지연 실험은 사후 분석이며 진단 과제 중 C2 범주의 Cover blocks 과제는 답 검출 detector를 사후에 고침. 코드와 benchmark는 공개 예정이라고만 적혀 있음.

**누리랩 연구와의 연결**

- 실행 전에 사라진 지시를 들고 있어야 하는 과제라서 robot memory와 history-aware VLA 연구의 평가 환경으로 바로 쓸 수 있음. keyframe을 주면 풀린다는 결과는 무엇을 언제 기억할지 고르는 memory 설계 문제로 이어짐.
- 같은 시작 장면에서 답만 바꾸는 counterfactual 장면 채택과, 선택 오류와 실행 오류를 가르는 detector는 failure diagnosis 실험 설계에 참고할 수 있음.

*대표 그림: 측정 결과가 아니라 benchmark 구성을 보여 주는 소개 그림임. point, sequence, direction, circle, path, hinge, shake, gap 8종 손짓마다 손짓 장면과 로봇 실행 장면, 지시문이 카드로 붙어 있고 가운데에 과제 27개·손짓 10종·범주 3개가 적혀 있음.*

---

### 14. Lumine 2: An Open Generalist Agent for Completing Full-Length AAA Games (72점)

[arXiv](https://arxiv.org/abs/2612.02332) · [PDF](https://arxiv.org/pdf/2612.02332) · [alphaXiv](https://www.alphaxiv.org/abs/2612.02332) (요약 있음) · [프로젝트 페이지](https://lumine2-ai.org)

- **저자**: Weihao Tan, Zhiyuan Hu, Bairen Yi, Longtao Zheng, Yuze Ma, Wentao Zhang, Liyuan Tan, Rundong Wang 외 9명
- **분야**: Embodied AI · robotics relevance 6/10 · 1차 스크리닝 74점
- **학회**: Meta 자체 양식 · 근거: 글꼴 OptimisticDisp, 학회 양식 아님
- **읽은 원문**: PDF 전문

> 화면 픽셀만 보고 키보드·마우스를 실시간으로 조작하는 9B 모델에 짧은 기억과 긴 기억, 두 단계의 memory를 붙여 상용 AAA 게임의 본편 스토리를 처음부터 끝까지 자율로 완주함. Cyberpunk 2077 본편을 23.7시간에 끝냈고 학습에 없던 확장팩 Phantom Liberty의 본편 스토리도 완주함.

**무슨 문제인가**

게임 API 없이 스크린샷과 키보드·마우스만으로 상용 게임을 하는 agent는 있었지만, 몇십 시간짜리 AAA 게임을 끝까지 마친 사례는 없었음. Cradle처럼 proprietary VLM을 쓰는 방식은 응답이 느려서 게임을 멈춰 놓고 생각해야 했음. 전작 Lumine 1은 실시간으로 몇 시간을 플레이했지만 최근 4초 화면만 기억했음. 실시간 제어를 유지하면서 몇 분 전에 세운 계획을 잊지 않는 것이 남은 문제였고, 쓸 만한 open model도 거의 없었음.

**어떻게 푸나**

Lumine 2는 Qwen3.5-9B를 backbone으로 하며, 720p 스크린샷을 5Hz로 받아 200ms 분량의 행동을 텍스트로 출력함. 행동 하나는 마우스 이동량과 33ms 단위 6칸의 누른 키 목록으로 이루어져 30Hz 키보드 제어가 됨. 매 step 첫 token으로 바로 행동할지, 먼저 생각(thought)을 쓰고 행동할지를 스스로 고름. 생각을 쓴 step의 화면·생각·행동 묶음은 episode로 저장되어 최대 15개까지 episodic history에 남고, 가득 차면 가장 오래된 것부터 빠짐. 그 사이의 화면·행동 쌍은 recent history로 최대 120 step(24초)까지 쌓이다가 새 생각이 나오면 한 번에 지워짐. 저자들은 이 context 관리를 SASH(Sliding-And-Sawtooth Hybrid)라 부름. recurrent layer에서는 지난 frame만 골라 빼낼 수 없음. 그래서 생각 직후의 recurrent layer 상태를 checkpoint로 저장하고, recent history를 지울 때 다시 계산 없이 그 상태로 되돌리는 전용 serving engine을 함께 만듦. 학습은 134개 게임 1만 시간 이상의 사람 플레이로 continual pretraining을 한 뒤, 4개 게임 288시간에 사람이 단 생각 주석으로 reasoning 학습을 함.

**결과**

- 본편 스토리 완주 기록: Cyberpunk 2077은 23.7시간, Marvel's Spider-Man 2는 약 23시간에 완주함. Genshin Impact는 새 계정에서 시작해 Mondstadt 스토리를 14.3시간에 마침. World of Warcraft에서는 새 캐릭터를 21시간 동안 31레벨까지 올림.
- 일반화: 학습 데이터에서 뺀 Cyberpunk 2077 확장팩 Phantom Liberty의 본편 스토리를 완주함. 평가한 35개 게임 중 14개는 학습에 없던 게임임.
- 응답 속도: speculative decoding, FP8 가중치·KV cache 등 serving 최적화를 단계별로 더함. 123K token context에서 20-token 행동 한 번을 내는 시간이 RTX 5090 기준 BF16 baseline 745ms에서 156ms로 내려감. 200ms 제어 주기 안에 들어오고, 최대 GPU 메모리는 22.4GB에서 14.1GB로 줄어듦.
- SASH memory 점검: offline replay에서 recent history(생각 사이의 화면·행동 쌍)의 84% 이상을 버려도 출력 행동 분포가 전체 history를 둔 경우와 거의 같다고 보고함.

**한계**

완주 결과는 게임마다 한 번씩 돌린 정성 기록이라, 반복 시행의 성공률이나 다른 agent와의 같은 조건 비교는 없음. SASH가 완주에 얼마나 기여했는지는 latency와 행동 분포 점검으로만 보였고, memory 방식을 바꾼 완주 실험은 없음. 저자들도 반복되는 실패가 목표 유지, 재방문 장소 인식 같은 memory와 in-context learning 문제라고 정리함.

**누리랩 연구와의 연결**

- 생각을 쓴 순간만 episode로 남기고 나머지 frame은 주기적으로 지우는 방식은 long-horizon VLA의 robot memory 설계에 바로 옮겨 볼 수 있음. 저자들이 모델 가중치와 8,788시간 플레이 데이터를 공개한다고 밝혀 비교 대상으로 쓸 수 있음.
- recurrent 상태 checkpoint와 speculative decoding으로 9B 모델을 200ms 안에 돌린 serving 설계는 실로봇 VLA의 실시간 추론에도 참고가 됨.

*대표 그림: 평가에 쓴 35개 게임의 표지 이미지를 5줄 7칸으로 늘어놓은 그림임. 원문 설명상 위 세 줄은 학습에 쓴 게임, 아래 두 줄은 학습에 없던 게임이며, 측정 결과는 담겨 있지 않음.*

---

### 15. BiWAM: A Lightweight Bimanual World-Action Model with Causal Interaction Modeling (66점)

[arXiv](https://arxiv.org/abs/2612.01138) · [PDF](https://arxiv.org/pdf/2612.01138) · [alphaXiv](https://www.alphaxiv.org/abs/2612.01138) (요약 있음) · [프로젝트 페이지](https://frank-f2022.github.io/projects/BiWAM)

- **저자**: Hongming Fu, Yuqi Yang, Zhimu Zhou, Junsen Zhang, Yixin Lin, Binhua Zuo, Bo Zhao
- **분야**: Manipulation · robotics relevance 9/10 · 1차 스크리닝 72점
- **읽은 원문**: PDF 전문

> 양팔 조작에서 팔마다 상태를 따로 뽑고, 앞선 두 팔 행동이 낳을 중간 시점의 장면 변화(consequence)를 예측해 그 뒤 행동에만 보여 주는 0.44B world-action model BiWAM을 제안함. clean 데모만으로 학습해 RoboTwin 2.0 randomized 조건 성공률 49.30%를 얻음. 3.30B인 π0.5는 46.00%임.

**무슨 문제인가**

양팔 조작에서는 한 팔의 행동이 다른 팔이 다룰 장면을 바꾸므로, 각 팔은 자기 작업 영역이 어떻게 변할지 알아야 함. 기존 world-action model(미래 장면과 행동을 함께 학습하는 policy)은 미래를 장면 전체 단위로 예측하므로, 예측된 변화가 어느 팔과 관련되는지가 드러나지 않음. 또 action chunk 끝 시점만 예측하면 chunk 중간에 나올 행동이 써야 할 중간 상태는 직접 학습되지 않음. 그래서 미래 예측의 내용을 팔별로 나누고, 그 예측이 행동 생성의 어느 위치에 들어갈지를 정하는 문제가 남음.

**어떻게 푸나**

BiWAM은 head·wrist 카메라 영상, 언어 지시, 고유감각을 입력으로 받아 두 팔의 50-step action chunk를 flow matching으로 출력함. 먼저 Florence-2 encoder가 만든 공유 visual-language feature에서 팔마다 학습된 query 4개가 cross-attention으로 팔별 상태 token을 뽑음(ArmPool). 이 상태는 고정된 Florence-2 teacher feature로 지도받음. 목표 feature는 demonstration의 end-effector 경로를 head 영상에 투영한 작업 영역과 그 팔의 wrist 영상에서 뽑음. 공유 action expert는 두 팔의 상태, 고유감각, 후보 행동 token, 그리고 10·20·30·40·50 step 뒤를 나타내는 consequence query를 함께 처리함. attention mask는 offset τ의 consequence가 τ 이전 두 팔 행동만 읽고, τ 이후 행동만 그 consequence를 읽게 함. consequence의 hidden state는 학습 때만 미래 frame feature로 지도받고, 추론 때는 미래 영상 없이 flow refinement step마다 새 후보 행동으로 다시 계산됨.

**결과**

- RoboTwin 2.0(양팔 시뮬레이션 과제 50개, 과제·조건당 100회 평가)의 clean 조건과 장면을 무작위로 바꾼 randomized 조건에서 평가하고, 과제당 clean 데모 50개로만 학습함. clean/randomized 성공률은 BiWAM(0.44B)이 71.18%/49.30%, π0.5(3.30B)가 70.70%/46.00%임. π0.5는 embodied pretraining을 쓴 모델이라 학습 데이터가 같은 비교는 아님. Florence-2-large와 384×384 입력을 쓴 BiWAM-L(0.84B)은 75.36%/62.74%임.
- 같은 벤치마크 ablation에서 팔별 상태와 consequence token을 모두 뺀 action-only 모델(B0)도 68.72%/47.00%임. 전체 모델과의 차이는 2.46/2.30퍼센트포인트임. action과 consequence 사이 mask를 양방향으로 푼 변형(T3)은 68.70%/45.00%로, mask를 바꾼 변형들 중 가장 낮음.
- 실제 AgileX PiPER-X 양팔에서 π0.5와 비교함. 학습에 없던 parcel을 포함한 soft parcel 정렬 성공률은 73.75%에서 81.25%로 오름(80회). rigid parcel 정렬은 72.50%에서 77.50%로 오름(80회). 상자 접기 후 장난감 넣기는 20.00%에서 65.00%로 오름(20회).
- RTX 4090에서 flow step 4회로 chunk를 만들 때 BiWAM은 20.05 Hz, GPU 메모리 1.96 GB임. π0.5는 7.19 Hz, 9.53 GB임.

**한계**

ablation에서 개선 폭 대부분은 B0 같은 경량 구조 자체에서 나오고, 제안한 세 요소가 더하는 것은 2~3퍼센트포인트 수준임. RoboTwin 결과의 seed 수와 분산은 본문에서 확인 불가해 이 차이가 잡음보다 큰지 판단하기 어려움. 작업 영역 지도는 demonstration 경로에 기대며, 실로봇 결과는 과제 3개를 과제별 checkpoint로 평가한 것이고 상자 과제는 20회뿐임.

**누리랩 연구와의 연결**

- 미래 feature 예측을 action chunk 안의 특정 위치에만 연결하는 mask 설계는 world model 예측을 행동 생성에 넣는 방식의 비교 대상이 됨. 실행 중 예측과 실제 관측의 차이를 failure detection 신호로 쓰는 실험으로 이어 볼 수 있음.
- 팔별 상태와 팔별 consequence를 나누는 방식은 양팔 manipulation VLA에서 어느 팔이 실패를 일으켰는지 가르는 진단 단위로 쓸 수 있음.

*대표 그림: 위쪽은 공유 장면에서 팔별 상태를 뽑고, 앞선 두 팔 행동으로 consequence를 예측해 뒤 행동에 넘기는 흐름을 그린 개념도로, 측정 결과가 아니라 방법 구조를 그린 그림임. 아래쪽은 RoboTwin 2.0 clean과 randomized 조건에서 모델별 parameter 수 대비 성공률을 원 크기로 표시한 그래프이며, BiWAM의 두 크기가 왼쪽 위에 놓임.*

---

## 오늘의 흐름

- **world action model의 사전학습과 데이터 구성**: WAM(미래 영상과 action을 함께 내는 world model)을 어떻게 사전학습하고 어떤 데이터를 넣을지 다룬 논문이 세 편임. 영상 stream과 action stream을 매 layer에서 섞거나([Reciprocal World-Action Pretraining](https://arxiv.org/abs/2612.00657)), 지시를 여러 시간 단위로 나눠 붙이고 사전학습 영상을 20만 시간까지 늘림([Kairos3.2](https://arxiv.org/abs/2612.00978)). action label 대부분을 지워도 성능이 유지된다는 분석도 나옴([World Action Models Are Strong Semi-Supervised Imitation Learners](https://arxiv.org/abs/2612.02020)).
- **예측 대상을 2D 영상 밖으로 넓힌 WAM**: 미래 pointmap과 촉각을 함께 예측하거나([Contact-WAM](https://arxiv.org/abs/2612.01086)), 3DGS latent 공간에서 미래를 생성함([GSWAM](https://arxiv.org/abs/2612.01342)). 양팔 각각의 앞선 후보 행동이 낳을 결과를 feature로 예측하고, 이 예측을 action chunk의 뒤쪽 행동에만 입력으로 주는 작은 모델도 있음([BiWAM](https://arxiv.org/abs/2612.01138)).
- **가중치를 고정한 policy를 test time에 고침**: 범용 agent가 WAM이 상상한 미래 영상을 고쳐 써서 로봇을 실패 상태에서 복구시킴([WASD](https://arxiv.org/abs/2612.02446)). attention이 몰리는 이미지 patch에 residual을 더해 고정 VLA의 움직임 방향을 바꾸는 방법도 나옴([Steering Policies with Emergent Registers](https://arxiv.org/abs/2612.01958)). 사람이 준 교정 방향을 memory에 저장해 두고 비슷한 상태에서 꺼내 sampling noise에 다시 쓰는 training-free 방법도 있음([MIKU](https://arxiv.org/abs/2612.00519)). 고정 VLA의 action chunk에 작은 보정만 더하는 residual RL도 있음([Regularized Online Residual RL](https://arxiv.org/abs/2612.01035)).
- **실패 진단을 학습 신호로 바꿈**: VLM이 실패 rollout을 진단해 교정 VQA를 만들고 action 학습과 함께 co-training함([ReViSE](https://arxiv.org/abs/2612.01887)). 손짓으로 준 지시를 VLA가 따르는지 재면서 선택 오류와 실행 오류를 나누는 benchmark도 나옴([GESTO](https://arxiv.org/abs/2612.01063)).
- **장면과 긴 과제를 기억하는 구조**: 관측마다 slot memory를 고치고 임의 pose의 feature를 읽어 내는 3D memory가 나옴([World Turing Machine](https://arxiv.org/abs/2612.00140)). agent가 행동 전에 생각 문장을 출력한 step만 episode로 남기는 두 시간 척도 memory로 AAA 게임 본편을 완주한 agent도 있음([Lumine 2](https://arxiv.org/abs/2612.02332)).

## 해볼 만한 연구

### VLM 실패 진단으로 사람 교정 memory를 대신하기
- 질문: ReViSE식 VLM 진단에서 나온 목표 물체 위치로 교정 방향을 만들면, 사람이 준 교정만큼 MIKU의 training-free memory가 성공률을 올리는지 밝힘.
- 첫 실험: LIBERO-plus(LIBERO 과제에 카메라 이동, 초기 자세 변경, 이미지 noise 같은 교란을 준 benchmark) 6개 과제에서 고정 π0.5에 MIKU를 붙이고 교정 출처만 바꿈. 사람 교정 1개, VLM 진단의 bounding box에서 계산한 방향, 무작위 방향의 성공률을 비교함.
- 가장 가까운 연구: [MIKU](https://arxiv.org/abs/2612.00519)는 교정자 1명의 사람 교정만 썼음. [ReViSE](https://arxiv.org/abs/2612.01887)는 진단을 재학습용 VQA로만 쓰고 test-time 교정에는 쓰지 않음.

### WAM 예측 오차로 실패 시점을 더 일찍 잡기
- 질문: WAM이 상상한 미래와 실제 관측의 차이가, gripper 위치로 잡기 실패를 감지하는 규칙보다 실패를 더 일찍, 더 넓은 종류에서 잡는지 밝힘.
- 첫 실험: LIBERO-Recover(policy가 만든 실패 상태에서 시작하는 복구 benchmark)에서 WASD가 쓴 WAM인 OpenWAM의 rollout을 모음. 비교 대상은 WASD의 gripper 규칙, video latent 예측 오차, 경과 step 수만으로 판정하는 baseline임. 각 detector의 AUROC와 감지 시점을 잼.
- 가장 가까운 연구: [WASD](https://arxiv.org/abs/2612.02446)는 개입 시점을 gripper 기반 감지에만 기댐. [Semi-Supervised Imitation Learners](https://arxiv.org/abs/2612.02020)는 미래 예측에서 action을 읽어 내는 부분(readout)의 오차를 데이터 수집 판단에만 썼음.

### 고정 policy에 목표를 넣는 개입 방식 비교
- 질문: 같은 목표 waypoint를 줄 때, 상상 미래 영상 편집과 register residual과 noise 덮어쓰기 중 어느 개입 방식이 실패 상태 복구 성공률을 가장 많이 올리는지 밝힘.
- 첫 실험: LIBERO-PRO swap(LIBERO 과제의 물체 위치를 학습 때와 다르게 옮긴 조건)에서 같은 3D waypoint를 세 방식으로 넣고 성공률과 계산 시간을 비교함. 먼저 WAM에도 action register(정보가 거의 없는데 action token의 attention이 몰리는 이미지 patch)가 생기는지 attention 평균으로 확인함.
- 가장 가까운 연구: [Steering Policies with Emergent Registers](https://arxiv.org/abs/2612.01958)는 VLA에서만 register를 찾았음. [WASD](https://arxiv.org/abs/2612.02446)는 미래 영상 편집을 text 지시와만 비교했음.

## 꼭 읽을 논문

- [WASD](https://arxiv.org/abs/2612.02446): 재학습 없이 미래 영상 편집만으로 실제 Franka 과제 성공을 60회 중 9회에서 48회로 늘림.
- [Steering Policies with Emergent Registers](https://arxiv.org/abs/2612.01958): 정보 없는 이미지 patch가 VLA 행동을 좌우한다는 분석과 그 위치를 이용한 test-time 조종을 함께 보임.
- [World Action Models Are Strong Semi-Supervised Imitation Learners](https://arxiv.org/abs/2612.02020): demonstration 20%에만 action label을 두고 나머지는 영상만 써도 전체 action 학습과 같은 성공률을 얻음. WAM 데이터 수집 계획을 다시 짤 근거가 됨.
- [Contact-WAM](https://arxiv.org/abs/2612.01086): 플러그가 포트 테두리에 걸린 USB 삽입에서, 촉각을 빼면 같은 모델의 회복 비율이 80%에서 5%로 내려가, 접촉 단계에 촉각이 필요하다는 정량 근거를 줌.
- [A Policy That Has Never Seen Its Robot](https://arxiv.org/abs/2612.01430): 한 로봇으로 학습한 policy를 다른 팔·gripper 실로봇에 옮겨도 원래 성공률의 84~100%를 유지함.

---

<details>
<summary><strong>전체 1차 스크리닝 결과 (814편, 점수순)</strong></summary>

<table><thead><tr><th>#</th><th>제목</th><th>점수</th><th>Robotics</th><th>분야</th><th>한 줄 근거</th></tr></thead><tbody>
<tr><td>1</td><td><a href='https://arxiv.org/abs/2612.00978'>Kairos3.2: Steerability-Centric Scaling of World-Action Pretraining for Reliable Embodied Agents</a></td><td>84</td><td>10</td><td>VLA</td><td>200K 시간 egocentric 사전학습 world-action model로 실로봇 few-shot 46.4%에서 75.0%, LIBERO-Plus 96.5%와 RoboCasa50 84.2%를 보고함, 규모 확대 성격이 있으나 steerability 설계와 실험 범위가 강함</td></tr>
<tr><td>2</td><td><a href='https://arxiv.org/abs/2612.00657'>Reciprocal World-Action Pretraining for Action-Only Control Across Embodiments</a></td><td>80</td><td>10</td><td>World Model</td><td>world와 action 스트림을 joint attention으로 양방향 결합하고 2D motion track으로 embodiment 무관 supervision을 줌. 여러 embodiment 적응과 action-only 추론 결과가 강함</td></tr>
<tr><td>3</td><td><a href='https://arxiv.org/abs/2612.01958'>Steering Policies with Emergent Registers</a></td><td>78</td><td>10</td><td>VLA</td><td>action register에 test-time residual을 줘 frozen VLA를 가중치 갱신 없이 steering함(RegiSteer). 공간 안전 제약도 지원하는 새 inference-time 제어 방식임</td></tr>
<tr><td>4</td><td><a href='https://arxiv.org/abs/2612.02020'>World Action Models Are Strong Semi-Supervised Imitation Learners</a></td><td>78</td><td>10</td><td>World Model</td><td>WAM이 action 없는 영상으로도 전체 action 학습과 비슷한 성능을 냄. 미래 예측과 action readout의 데이터 요구량을 분리해 수집 규칙을 제시하나 시뮬레이션 2개 benchmark 한정임</td></tr>
<tr><td>5</td><td><a href='https://arxiv.org/abs/2612.01086'>Contact-WAM: Unifying Geometry and Touch in World Action Models</a></td><td>78</td><td>10</td><td>World Model</td><td>형상, 의미, 촉각까지 함께 예측하는 10.5B world action model임. 실제 USB 삽입 90%로 pi0.5의 23%를 크게 넘고 touch 제거 시 30%로 떨어짐</td></tr>
<tr><td>6</td><td><a href='https://arxiv.org/abs/2612.00140'>World Turing Machine: Learning Read-Write Memory for 3D Worlds</a></td><td>77</td><td>7</td><td>World Model</td><td>학습된 read-write 주소-내용 memory로 3D 세계 모델을 만들고 pose 탐색만으로 ViewSuite 68.5% 달성하는 robot memory 관점의 새 표현임</td></tr>
<tr><td>7</td><td><a href='https://arxiv.org/abs/2612.01063'>GESTO: Can Robot Policies Act on What We Mean, Not Just What We Say?</a></td><td>76</td><td>9</td><td>VLA</td><td>제스처와 언어를 함께 쓰는 지시 benchmark를 새로 제안하고 pi0.5가 chance 수준임을 보임, 시뮬레이션 27개 과제 한정임</td></tr>
<tr><td>8</td><td><a href='https://arxiv.org/abs/2612.00519'>MIKU: Training-Free Adaptation of Vision-Language-Action Models via Retrieval-Augmented Flow Steering</a></td><td>75</td><td>10</td><td>VLA</td><td>사람 개입을 latent key와 방향 쌍으로 저장하고 flow-matching VLA noise에 다시 써 training-free로 적응함. 한 episode로 성공률 24%에서 68%로 오름</td></tr>
<tr><td>9</td><td><a href='https://arxiv.org/abs/2612.01887'>ReViSE: From Expert Intervention to Corrective Visual Supervision for Iterative Policy Improvement</a></td><td>74</td><td>9</td><td>VLA</td><td>VLM이 실패 rollout을 진단해 만든 교정 VQA로 VLA를 반복 개선함. LIBERO-PRO와 실로봇 소매 과제를 포함해 실패 복구 연결이 강함</td></tr>
<tr><td>10</td><td><a href='https://arxiv.org/abs/2612.02332'>Lumine 2: An Open Generalist Agent for Completing Full-Length AAA Games</a></td><td>74</td><td>6</td><td>Embodied AI</td><td>10,000시간 게임 데이터로 AAA 게임 본편을 실시간 완주하고 미학습 확장팩까지 일반화함, 두 시간 척도 memory와 가중치 공개가 강점이나 게임 도메인임</td></tr>
<tr><td>11</td><td><a href='https://arxiv.org/abs/2612.01035'>Regularized Online Residual RL for High-Dimensional Action Chunks</a></td><td>72</td><td>10</td><td>RL</td><td>고차원 action chunk에서 정규화된 residual online RL로 사전학습 VLA를 개선함. 580차원 실로봇 조립 성공률이 33.3%에서 80.0%로 오름</td></tr>
<tr><td>12</td><td><a href='https://arxiv.org/abs/2612.01342'>GSWAM: A Unified Gaussian World Action Model for Robotic Manipulation</a></td><td>72</td><td>10</td><td>World Model</td><td>3DGS 잠재 공간에서 장면 동역학과 행동을 함께 생성하는 Gaussian world action model임. 3D 표현 기반이 신선하며 시뮬레이션과 실로봇을 모두 평가함</td></tr>
<tr><td>13</td><td><a href='https://arxiv.org/abs/2612.01430'>A Policy That Has Never Seen Its Robot: Action Fields for Visuomotor Imitation</a></td><td>72</td><td>10</td><td>Manipulation</td><td>로봇을 관측에서 지우고 top-down action field로 출력하는 정책임. 9개 시뮬레이션 로봇과 실로봇에 제로샷 이전하는 새 formulation임</td></tr>
<tr><td>14</td><td><a href='https://arxiv.org/abs/2612.02446'>WASD: Writing Agents Steer Dreams</a></td><td>72</td><td>10</td><td>World Model</td><td>agent가 WAM의 상상 미래를 고쳐 쓰는 방식으로 failure 복구함. 지침 한계를 인정하며 LIBERO-Recover에서 52.2%에서 67.0%로 오름</td></tr>
<tr><td>15</td><td><a href='https://arxiv.org/abs/2612.01138'>BiWAM: A Lightweight Bimanual World-Action Model with Causal Interaction Modeling</a></td><td>72</td><td>9</td><td>World Model</td><td>양팔 조작용 경량 world-action model로 팔별 상태와 인과적 결과 예측을 결합하며 RoboTwin 2.0에서 0.44B로 pi0.5를 넘으나 시뮬레이션 위주임</td></tr>
<tr><td>16</td><td><a href='https://arxiv.org/abs/2612.01411'>DexUnity: Towards Unified Cross-Embodiment World Models for Dexterous Manipulation</a></td><td>72</td><td>9</td><td>World Model</td><td>사람 egocentric 영상과 로봇 데이터를 공유 기하 표현으로 묶는 dexterous action-conditioned world model로 cross-embodiment 전이를 보이나 실제 policy 성능 검증은 불확실함</td></tr>
<tr><td>17</td><td><a href='https://arxiv.org/abs/2612.02077'>LeanWAM: Lean Imagination for Efficient World Action Model Training</a></td><td>72</td><td>9</td><td>World Model</td><td>boundary-anchored sparse depth routing으로 WAM 학습 비용을 최대 2.04배 줄이면서 성공률도 올림. LIBERO, RoboTwin, 실로봇 조작까지 검증함</td></tr>
<tr><td>18</td><td><a href='https://arxiv.org/abs/2612.00289'>Proxy2Policy: From a Single Image to Robot Policies via a Proxy Scene</a></td><td>72</td><td>9</td><td>Manipulation</td><td>단일 RGB-D에서 proxy scene으로 궤적을, 비디오 생성으로 관측을 만드는 demonstration 합성임. 실로봇 평균 73.8%로 최강 baseline의 1.7배임</td></tr>
<tr><td>19</td><td><a href='https://arxiv.org/abs/2612.00607'>Perceptive whole-body loco-manipulation in the wild</a></td><td>72</td><td>9</td><td>Manipulation</td><td>거친 지형에서 정밀 end-effector twist를 추적하는 whole-body 정책을 실기에서 검증함. 사족과 휴머노이드 모두 적용하고 Science Robotics 수준의 시연임</td></tr>
<tr><td>20</td><td><a href='https://arxiv.org/abs/2612.01651'>World Models on Segmentation Features enable Mask-Guided Planning</a></td><td>72</td><td>8</td><td>World Model</td><td>frozen SAM3 특징 위 world model로 목표 이미지 대신 언어 기반 mask를 gIoU 비용으로 planning하며 navigation, reaching, manipulation 4개 환경에서 검증해 test-time planning에 잘 맞음</td></tr>
<tr><td>21</td><td><a href='https://arxiv.org/abs/2612.02444'>What if ...? Interventional Resimulation of Physical Interactions from Video</a></td><td>72</td><td>7</td><td>World Model</td><td>3D force 개입과 물체 제거 counterfactual을 영상 도메인에서 resimulation함. 합성 tetrad 데이터로 학습해 실제 영상에 zero-shot 일반화하며 counterfactual 추론과 world model에 직접 연결됨</td></tr>
<tr><td>22</td><td><a href='https://arxiv.org/abs/2612.00919'>Residual Ordered Action Tokenization</a></td><td>70</td><td>9</td><td>VLA</td><td>VLA용 ordered action tokenizer에 residual quantization을 도입해 anytime decoding을 유지하며 실로봇 2과제 포함하나 OAT 대비 개선 폭이 작은 module 수준임</td></tr>
<tr><td>23</td><td><a href='https://arxiv.org/abs/2612.01298'>Consecutive Action Chunks Generation for Vision-Language-Action Models</a></td><td>70</td><td>9</td><td>VLA</td><td>action chunk 경계 불연속을 attention 기반 dispersion 예측과 history 참조로 줄이며 실로봇 60%에서 78%로 오르나 LIBERO 이득은 작음</td></tr>
<tr><td>24</td><td><a href='https://arxiv.org/abs/2612.00125'>SwapBot In The Wild: Learning Complex Robot Manipulation with Sensorized Tool-Centric End-Effectors</a></td><td>70</td><td>9</td><td>Manipulation</td><td>도구형 end-effector 촉각 센서 인터페이스와 tactile을 action target으로 쓰는 TAS임. 장기 contact-rich 과제 성공률 33%에서 83%로 오름</td></tr>
<tr><td>25</td><td><a href='https://arxiv.org/abs/2612.02196'>FoundationFlow: Simple, Direct, and Zero-Shot Scene Flow Estimation</a></td><td>70</td><td>8</td><td>3D Vision</td><td>시뮬레이션만 학습해 zero-shot으로 metric scene flow를 예측함. 로봇 조작 합성 데이터와 다영역 benchmark를 제공해 embodied 인식 기반으로 유용함</td></tr>
<tr><td>26</td><td><a href='https://arxiv.org/abs/2612.00695'>Same Goal, Wrong Plan-Goal-Image Attacks on World-Model Planning</a></td><td>70</td><td>8</td><td>World Model</td><td>world model planner의 goal 이미지를 살짝 바꿔 계획을 실패시키는 공격임. DINO-WM과 LeWM의 취약성을 보이는 failure 분석임</td></tr>
<tr><td>27</td><td><a href='https://arxiv.org/abs/2612.01869'>Beyond Single Goal Images: Learning Goal Metrics for LeWorldModel Planning</a></td><td>70</td><td>8</td><td>World Model</td><td>LeWorldModel 계획에서 goal metric을 학습해 단일 goal image 한계를 넘음, world model planning에 직접 연관됨</td></tr>
<tr><td>28</td><td><a href='https://arxiv.org/abs/2612.01467'>PONIX: Pseudo-Task-Free Continual Adaptation of Vision-Language-Action Models</a></td><td>68</td><td>10</td><td>VLA</td><td>task 경계 없는 VLA continual adaptation 설정과 exemplar-free expert routing 방법임. GR00T와 pi0 등에서 평가하고 실로봇 검증도 있음</td></tr>
<tr><td>29</td><td><a href='https://arxiv.org/abs/2612.01879'>Control Trajectory Learning for World Action Models via Hierarchical Action-Structured Predictive Alignment</a></td><td>68</td><td>10</td><td>World Model</td><td>제어 채널별 trajectory token과 DCT 계수 계층 supervision을 쓰는 WAM임. RoboTwin 94.17%이고 action 표현이 새로움</td></tr>
<tr><td>30</td><td><a href='https://arxiv.org/abs/2612.00846'>ORCAs: Orchestrated Coding Agents for Scalable Demonstration Generation via Planning Program Synthesis</a></td><td>68</td><td>9</td><td>Manipulation</td><td>코딩 agent가 시연 없이 TAMP expert 프로그램을 짜고 demonstration을 대량 생성함. 실제 두 과제에서 평균 85%임</td></tr>
<tr><td>31</td><td><a href='https://arxiv.org/abs/2612.00969'>WorldLifter: Photorealistic, Controllable, and Physics-Grounded Scene Generation from a Single Image</a></td><td>68</td><td>9</td><td>World Model</td><td>단일 이미지에서 물리 시뮬레이션에 근거한 행동 제어형 로봇 비디오를 생성함. 생성 경험이 정책 성능을 올리는 것도 보임</td></tr>
<tr><td>32</td><td><a href='https://arxiv.org/abs/2612.01397'>SOLE Searching: Simulated Foot Drops for Perceptive Humanoid Locomotion</a></td><td>68</td><td>9</td><td>RL</td><td>시뮬레이션 foot drop으로 foothold affordance 라벨을 만들어 인지형 humanoid 보행을 학습함. 34개 지형에서 95%이고 실기 제로샷임</td></tr>
<tr><td>33</td><td><a href='https://arxiv.org/abs/2612.01632'>Re-enact, Don&#x27;t Reconstruct: Compiling Human Videos into Physically Grounded Humanoid Data</a></td><td>68</td><td>9</td><td>Manipulation</td><td>사람 영상을 복원하지 않고 task 수준으로 재연해 휴머노이드 데이터를 만듦. 4D 복원이 실패하는 경우를 다루나 정량 근거가 불명확함</td></tr>
<tr><td>34</td><td><a href='https://arxiv.org/abs/2612.02072'>CliffStop: How many steps do WAMs need?</a></td><td>68</td><td>9</td><td>World Model</td><td>WAM이 denoiser를 몇 번 호출해야 하는지 training-free로 정하는 CliffStop임. 성공률 변화 -0.7-+0.1포인트로 3.6-18.3배 가속함</td></tr>
<tr><td>35</td><td><a href='https://arxiv.org/abs/2612.00917'>Can VLMs Reason When to Stop for Human Safety?</a></td><td>68</td><td>8</td><td>Embodied AI</td><td>VLA 기반 로봇이 사람이 끼어들 때 계속할지 멈출지 예측하는 안전 추론 benchmark로 failure 예방 관점에서 직접 관련 있으나 benchmark 기여임</td></tr>
<tr><td>36</td><td><a href='https://arxiv.org/abs/2612.01192'>When Attribute Cues Bypass Prohibitions: Evaluating Constraint Adherence in Vision-Language-Action Models</a></td><td>68</td><td>8</td><td>VLA</td><td>VLA 12종이 금지 물체를 속성 묘사로 우회 선택하는 취약점을 benchmark로 보이며 안전 평가 관점에서 의미 있으나 시뮬레이션 평가 위주임</td></tr>
<tr><td>37</td><td><a href='https://arxiv.org/abs/2612.01567'>ArbiterVLN: Bounded Test-Time Arbitration for Vision-and-Language Navigation</a></td><td>68</td><td>8</td><td>Navigation</td><td>frozen VLN policy에 후보 action chunk를 critic으로 중재하는 test-time 개선으로 inference-time planning 주제와 맞으나 이득이 1.9~4.4퍼센트포인트로 작음</td></tr>
<tr><td>38</td><td><a href='https://arxiv.org/abs/2612.00532'>Plan2Pose: Prescient Downward Refinement of Symbolic Plans over Long Horizons</a></td><td>68</td><td>8</td><td>TAMP</td><td>PDDL 계획 전체를 보는 predicate 무관 placement field로 기호 계획을 pose로 정제함. 길이 17-20 계획에서 95.5% 달성하나 합성 데이터 위주임</td></tr>
<tr><td>39</td><td><a href='https://arxiv.org/abs/2612.01440'>DreamPulse: Multi-Rate RGB-Event Sensing for World Action Models</a></td><td>68</td><td>8</td><td>World Model</td><td>RGB와 event 센서를 다중 rate로 쓰는 world action model, 조작 대상이며 새 센서 modality 활용이 흥미로움</td></tr>
<tr><td>40</td><td><a href='https://arxiv.org/abs/2612.01211'>FaB-Fly: Foresight and Backtracking for Aerial Vision-and-Language Navigation</a></td><td>68</td><td>7</td><td>Navigation</td><td>aerial VLN에서 video world model로 후보 결과를 미리 예측하고 오선택 시 backtracking하는 failure recovery 구조로 흥미로우나 zero-shot 계산 비용이 큼</td></tr>
<tr><td>41</td><td><a href='https://arxiv.org/abs/2612.01380'>OnQue: Spatial Memory with Query-adaptive Agentic Graphs for Streaming 3D Visual Grounding</a></td><td>68</td><td>7</td><td>Embodied AI</td><td>streaming 3DGS persistent memory와 query별 agentic graph로 3D grounding을 하며 저장과 계산을 줄이는 robot memory/scene graph 구조임</td></tr>
<tr><td>42</td><td><a href='https://arxiv.org/abs/2612.01495'>PhysMap: Online Gaussian Splatting Mapping of Physical Parameters for Interactive Scenes</a></td><td>68</td><td>7</td><td>3D Vision</td><td>online Gaussian SLAM에서 밀도와 강성 등 물리 파라미터를 추정하고 상호작용으로 갱신하며 다음 측정 대상을 고르는 active perception 요소가 있음</td></tr>
<tr><td>43</td><td><a href='https://arxiv.org/abs/2612.02452'>CohereWorld: Reinforcing Spatial and Long-Horizon Consistency in Interactive World Models</a></td><td>68</td><td>7</td><td>World Model</td><td>interactive world model의 시점 변화와 장기 탐색 일관성을 RL로 강화함. 공간 메모리 관점에서 관련성 높음</td></tr>
<tr><td>44</td><td><a href='https://arxiv.org/abs/2612.02433'>Relate2Act: A Relationship-Conditioned Policy for Long-Horizon Manipulation</a></td><td>66</td><td>10</td><td>Manipulation</td><td>관계 조건 정책으로 장기 manipulation의 진행 추적과 객체 grounding을 갱신함. 전체 성공률 78.9%로 3DDA 46.0%를 넘고 실로봇도 평가함</td></tr>
<tr><td>45</td><td><a href='https://arxiv.org/abs/2612.00916'>DexLaWAM: Geometry-Grounded Latent World Action Model for Dexterous Manipulation</a></td><td>66</td><td>9</td><td>World Model</td><td>기하 supervision을 쓴 latent world-action 모델로 양손 dexterous 조작함. DexJoCo 42.7%로 pi0.5를 넘으나 절대 성공률은 낮음</td></tr>
<tr><td>46</td><td><a href='https://arxiv.org/abs/2612.00920'>RETAIN: Online Visual Query Localisation with Bounded Object-Level Memory</a></td><td>66</td><td>7</td><td>Embodied AI</td><td>고정 slot 객체 memory로 streaming egocentric 영상에서 query에 답하는 robot memory 구조이며 Ego4D에서 10~44배 빠르고 정확도도 오름</td></tr>
<tr><td>47</td><td><a href='https://arxiv.org/abs/2612.01170'>USGLoc: Uncertainty-Aware Visual Localization via 3D Evidential Semantic Gaussian Splatting</a></td><td>66</td><td>7</td><td>3D Vision</td><td>evidential semantic 3DGS로 pose와 불확실성을 함께 추정해 Bayesian filter에 넣을 수 있으며 7Scenes에서 정확도도 높아 로봇 localization에 유용함</td></tr>
<tr><td>48</td><td><a href='https://arxiv.org/abs/2612.01173'>RePin: Benchmarking Interaction-Grounded Object Memory in Egocentric Video</a></td><td>66</td><td>7</td><td>Embodied AI</td><td>egocentric 영상에서 물체가 옮겨진 뒤 위치를 갱신하는 object memory를 평가하는 benchmark로 robot memory 관점에서 직접 관련 있고 모델의 갱신 실패를 보임</td></tr>
<tr><td>49</td><td><a href='https://arxiv.org/abs/2612.01257'>SparTrack3D: Spatial Attention Distributions for Robust Tracking in 3D</a></td><td>66</td><td>7</td><td>3D Vision</td><td>가림 구간까지 3D point tracking을 하는 attention 분포 방법과 BEHAVIOR-1K 로봇 가림 benchmark를 제시하며 object-centric 4D 표현에 관련됨</td></tr>
<tr><td>50</td><td><a href='https://arxiv.org/abs/2612.01376'>CounterStrike-25K: A Large, Multi-View Gameplay Dataset for Multi-Agent Imitation Learning &amp; Shared World Modeling</a></td><td>66</td><td>7</td><td>World Model</td><td>멀티뷰 게임플레이 데이터셋으로 multi-agent imitation과 shared world model 학습 지원, 데이터셋 기여 중심임</td></tr>
<tr><td>51</td><td><a href='https://arxiv.org/abs/2612.00260'>AuditMap: Self-Auditing Spatial Video Agents with Persistent Map</a></td><td>66</td><td>6</td><td>Embodied AI</td><td>공간 추론 VLM agent가 3D 측정 tool 호출을 스스로 검증하고 persistent map에 증거를 저장하는 failure 점검 구조로 embodied spatial reasoning과 잘 맞음</td></tr>
<tr><td>52</td><td><a href='https://arxiv.org/abs/2612.01237'>ShiftWM-Bench: Planning with Frozen Latent World Models under Hidden Within-Episode Dynamics Shifts</a></td><td>65</td><td>9</td><td>World Model</td><td>frozen latent world model 계획에서 숨은 dynamics 변화를 다루는 benchmark와 belief 복구 기법임. 평균 성공률 47.7%에서 72.7%로 오르나 접촉 마찰 근사는 해로움</td></tr>
<tr><td>53</td><td><a href='https://arxiv.org/abs/2612.01407'>DexFaith: Faithful Dexterous Replay from Monocular Videos via Metric Anchoring and Replay Verification</a></td><td>65</td><td>9</td><td>Manipulation</td><td>단안 영상에서 metric 정렬과 시뮬레이션 검증으로 충실한 dexterous replay를 만듦. 충실도와 실행 가능성을 따로 평가하는 점이 좋음</td></tr>
<tr><td>54</td><td><a href='https://arxiv.org/abs/2612.01416'>LATCH-VLA: Binding Historical Events to Closed-Loop Robot Actions</a></td><td>65</td><td>9</td><td>VLA</td><td>과거 이벤트를 객체별 행동 조건에 묶는 memory VLA임. RoboMME 91.25%이나 4.69포인트 개선 폭이 작음</td></tr>
<tr><td>55</td><td><a href='https://arxiv.org/abs/2612.01719'>DyWAM: World Action Models with Imagination Dynamics for Efficient Robotic Manipulation</a></td><td>65</td><td>9</td><td>World Model</td><td>WAM 추론의 step, branch, token 중복을 동적 router로 줄임. FLOPs 3.2-11.1배 절감하고 성공률 98.85%를 유지하는 효율 연구임</td></tr>
<tr><td>56</td><td><a href='https://arxiv.org/abs/2612.01893'>KnowinAgent-for-RoboDojo Technical Report</a></td><td>65</td><td>9</td><td>Embodied AI</td><td>고정 VLM과 코딩 agent가 시연 없이 양팔 조작 skill을 연습으로 갱신함. RoboDojo 82.8%이고 RoboTwin 95%이나 프롬프트 harness 성격임</td></tr>
<tr><td>57</td><td><a href='https://arxiv.org/abs/2612.02290'>GigaEvo-Robotics: From Failed Rollouts to Reusable Skills for Long-Horizon Tasks in Simulation and on Real Robots</a></td><td>65</td><td>9</td><td>Manipulation</td><td>코딩 agent와 quality-diversity 진화로 실패 rollout에서 재사용 skill 라이브러리를 만듦. BEHAVIOR-1K와 MIKASA 등 광범위한 평가이나 일부 수치는 자체 설정임</td></tr>
<tr><td>58</td><td><a href='https://arxiv.org/abs/2612.01457'>Redraft, Don&#x27;t Resample: When Test-Time Compute Scales in Generative 3D Reconstruction</a></td><td>65</td><td>5</td><td>3D Vision</td><td>생성 3D 복원에서 resampling보다 VLM 편집과 검토를 반복하는 test-time compute 사용 방식을 제시하고 F-score를 크게 올려 test-time optimization 주제와 맞음</td></tr>
<tr><td>59</td><td><a href='https://arxiv.org/abs/2612.01057'>3D Manipulation Sketches Make Robot Data Generation Controllable</a></td><td>64</td><td>9</td><td>Manipulation</td><td>편집 가능한 3D sketch로 비디오 생성을 제어해 시연을 합성함. 동작 제어 정확도 70.31%이고 실로봇 pi0.5가 23%에서 41%로 오름</td></tr>
<tr><td>60</td><td><a href='https://arxiv.org/abs/2612.00210'>TracksTo4DGS: Feed-Forward 4D Gaussian Splatting from Dense Tracks</a></td><td>63</td><td>6</td><td>3D Vision</td><td>frozen tracking/geometry foundation model 출력에서 feed-forward 4DGS를 만들어 egocentric 영상 zero-shot 일반화와 PSNR 3.1dB 향상을 보임</td></tr>
<tr><td>61</td><td><a href='https://arxiv.org/abs/2612.00939'>Mixture of Policies: Routing Generalist, Specialist, and Self-Improving Policies for BEHAVIOR-1K 2026</a></td><td>62</td><td>9</td><td>Manipulation</td><td>BEHAVIOR-1K 챌린지에서 π0.5 generalist, specialist, coding agent 기반 TAMP wrapper를 task별 라우팅함. 성공률 17.9%에서 30.4%로 올랐으나 대회 보고임</td></tr>
<tr><td>62</td><td><a href='https://arxiv.org/abs/2612.00827'>M-TaSA: Two-Phased Deep Predictive Learning of Multi-Fingertip Tactile Sensory Attenuation for In-Hand Grasp and Manipulation</a></td><td>62</td><td>9</td><td>Manipulation</td><td>자기 접촉 촉각을 먼저 예측하고 manipulation 정책에 넣는 sensory attenuation임. 13개 물체에서 성공률 46%에서 70%로 오름</td></tr>
<tr><td>63</td><td><a href='https://arxiv.org/abs/2612.00984'>Resource-Efficient Cloud-Assisted VLA Robot Manipulation Robust Against Communication Delay</a></td><td>62</td><td>9</td><td>VLA</td><td>원격 VLM의 latent token을 로봇의 소형 VLA가 받는 cloud 협업 제어임. 통신 지연 하에서 LIBERO-Long 91%이나 시뮬레이션 한정임</td></tr>
<tr><td>64</td><td><a href='https://arxiv.org/abs/2612.01109'>TouchMem: Improving Embodied Coding Agents with Tactile Memory</a></td><td>62</td><td>9</td><td>Manipulation</td><td>코딩 agent에 촉각 표현과 메모리 압축 및 검색을 붙임. 자체 benchmark 8과제와 실로봇 2과제에서 향상되나 baseline이 약함</td></tr>
<tr><td>65</td><td><a href='https://arxiv.org/abs/2612.01427'>DQ-Flow: Depth-Supervised Query Flow Matching for Humanoid Whole-Body Loco-Manipulation</a></td><td>62</td><td>9</td><td>Manipulation</td><td>depth supervision 쿼리로 휴머노이드 loco-manipulation 정책을 개선함. 실로봇 4과제에서 45.0%에서 76.25%로 오름</td></tr>
<tr><td>66</td><td><a href='https://arxiv.org/abs/2612.01901'>CueBridge-WAM: Learning to Follow Human Demonstrations from Robot-Derived Task Contexts</a></td><td>62</td><td>9</td><td>World Model</td><td>로봇 실행에서 만든 task context로 사람 시연 조건 제어를 학습하는 WAM임. unseen task 58.3%이나 절대 성능이 중간임</td></tr>
<tr><td>67</td><td><a href='https://arxiv.org/abs/2612.02078'>SpeedWAM: Motion-Aware Adaptive Speed Control for Robot Manipulation</a></td><td>62</td><td>9</td><td>World Model</td><td>속도 조건 WAM으로 작업 속도를 적응적으로 조절함. 1.77배 단축하고 실로봇에서 1.67배 빠르면서 성공률도 유지함</td></tr>
<tr><td>68</td><td><a href='https://arxiv.org/abs/2612.01225'>SCAR: Stage-Contracted Adaptation and Refinement of Executable Code Policies for Robot Manipulation</a></td><td>62</td><td>8</td><td>Manipulation</td><td>단계 계약과 fresh-state 검증으로 다단계 code policy의 실패를 막고 재계획하며 실로봇 0/10에서 8/10을 보이나 sim 개선폭이 작고 실로봇 규모가 작음</td></tr>
<tr><td>69</td><td><a href='https://arxiv.org/abs/2612.00725'>PuzzleMixEscape: Let Multimodal Large Language Models Explore, Think, and Act</a></td><td>62</td><td>8</td><td>Embodied AI</td><td>3D 탈출 방 benchmark로 MLLM의 탐색, 추론, 실행 간 격차를 보임. 장기 상태 손실 완화용 CoordMem 메모리도 제안함</td></tr>
<tr><td>70</td><td><a href='https://arxiv.org/abs/2612.00757'>FLINT: Finite-Time Heat-Flow Integration for Nonconvex Trajectory Optimization</a></td><td>62</td><td>8</td><td>Planning</td><td>heat flow 기반 궤적 최적화로 수십 ms 해를 구함. 다른 optimizer보다 1-4 order 빠르고 7축 팔과 휴머노이드에서 검증함</td></tr>
<tr><td>71</td><td><a href='https://arxiv.org/abs/2612.01730'>Xiaomi-Robotics-U1: Controllable Multi-View Generation and Editing for Embodied Intelligence</a></td><td>62</td><td>8</td><td>Generative</td><td>34B 다중 시점 임베디드 편집 모델임. 편집 증강으로 실로봇 OOD 성공률 11.1%에서 82.2%로 오르나 평가 근거가 비공개 모델 채점에 의존함</td></tr>
<tr><td>72</td><td><a href='https://arxiv.org/abs/2612.01741'>From Demonstrations to Symbolic Planning: Robotic Scene Graph Generation via Symbolic-Consistent Temporal Abstraction</a></td><td>62</td><td>8</td><td>Scene Graph</td><td>시연에서 기호적으로 일관된 segment와 scene graph, PDDL 연산자를 자동 추출함. 기호 계획과 연결되나 실험 규모가 작음</td></tr>
<tr><td>73</td><td><a href='https://arxiv.org/abs/2612.01530'>ContextWorld: Benchmarking In-Context Dynamics Adaptation in Latent World Models</a></td><td>62</td><td>7</td><td>World Model</td><td>latent world model이 상호작용 이력으로 dynamics에 적응하는지 counterfactual로 재는 benchmark임. 예측 loss와 적응 능력의 괴리를 보임</td></tr>
<tr><td>74</td><td><a href='https://arxiv.org/abs/2612.02359'>Ocula: Active Sparse Perception Makes Better Visual Encoders</a></td><td>62</td><td>6</td><td>Video</td><td>능동적 sparse 시선 이동으로 visual encoder를 학습함. active perception 아이디어이나 로봇 검증은 없음</td></tr>
<tr><td>75</td><td><a href='https://arxiv.org/abs/2612.01586'>PRISM: Persistent Recursive Implicit Stream Memory for Gaming VLA</a></td><td>62</td><td>6</td><td>VLA</td><td>게임 VLA용 persistent 재귀 memory로 긴 시각 history 지연 문제 해결, 로봇 VLA memory와 연결됨</td></tr>
<tr><td>76</td><td><a href='https://arxiv.org/abs/2612.01686'>One 4RROW, Every Target: Unified 4D Reconstruction and Recognition</a></td><td>62</td><td>5</td><td>3D Vision</td><td>4D 재구성, 3D 추적, 인스턴스 분할을 한 feedforward 모델로 통합함. 동적 장면 이해에 유용하나 로봇 직접 적용은 없음</td></tr>
<tr><td>77</td><td><a href='https://arxiv.org/abs/2612.00146'>ARISE: Augmented-Reality Intervention with Action Preview and Spatial Editing for Robot Policy Adaptation</a></td><td>60</td><td>9</td><td>Manipulation</td><td>AR로 action chunk를 미리 보고 waypoint를 고치는 human-in-the-loop 보정 시스템임. 실로봇 3과제에서 성공률 10.6%에서 85-92%로 오름</td></tr>
<tr><td>78</td><td><a href='https://arxiv.org/abs/2612.01123'>DexIC: Dexterous Humanoid Agile Object Interaction Control and Skill Composition via World Models</a></td><td>60</td><td>9</td><td>Manipulation</td><td>휴머노이드 손가락-물체 world model 제어와 LLM이 쓴 skill 합성임. 접촉 목적함수로 lift 21.9%에서 87.5%로 오르나 실기는 단일 box 시도뿐임</td></tr>
<tr><td>79</td><td><a href='https://arxiv.org/abs/2612.01845'>Anticipating Physical Consequences: Skill-Conditioned World Tokens for Robotic Manipulation</a></td><td>60</td><td>9</td><td>VLA</td><td>skill 조건 world token으로 3D 물리 foresight를 VLA에 넣음. 아이디어는 합리적이나 초록에 수치가 없음</td></tr>
<tr><td>80</td><td><a href='https://arxiv.org/abs/2612.00711'>ReKAP: Residual Koopman Adaptation of Pretrained World Models</a></td><td>60</td><td>8</td><td>World Model</td><td>사전학습 world model을 online residual Koopman 보정으로 적응시킴. 보정이 유익한 조건과 해로운 조건을 구분해 보여 줌</td></tr>
<tr><td>81</td><td><a href='https://arxiv.org/abs/2612.00910'>Long-Horizon Online Planning via Temporal Hierarchical Diffusion</a></td><td>60</td><td>8</td><td>Planning</td><td>트리 구조 diffusion planner로 계획 비용이 O(log T)임. Franka에서 160Hz 계획하고 value function 없이 장기 과제를 해결함</td></tr>
<tr><td>82</td><td><a href='https://arxiv.org/abs/2612.01326'>Infusing Visuophysical Object-World Properties into Generalized Feature Extraction Image Encoders</a></td><td>60</td><td>7</td><td>Manipulation</td><td>frozen RGBD backbone에 물체의 3D 형상과 무게중심 등 visuophysical 속성 supervision을 주입해 ManiSkill과 grasp 성능을 올리나 절대 성공률이 낮고 규모가 작음</td></tr>
<tr><td>83</td><td><a href='https://arxiv.org/abs/2612.01439'>BioAVNav: Emulating Biological Multisensory Integration in a Hierarchical Framework for Audio-Visual Navigation</a></td><td>60</td><td>7</td><td>Navigation</td><td>생물 영감 다중감각 계층 구조의 audio-visual navigation, 방법 작고 시뮬레이션 위주로 보임</td></tr>
<tr><td>84</td><td><a href='https://arxiv.org/abs/2612.00270'>WM-TRUST: Beyond Perceptual Fidelity, Auditing World Model Trustworthiness and Causal Consistency</a></td><td>60</td><td>6</td><td>World Model</td><td>world model의 신뢰성과 인과 일관성을 8개 차원으로 감사하는 benchmark이며 로보틱스 포함하나 분석 중심임</td></tr>
<tr><td>85</td><td><a href='https://arxiv.org/abs/2612.02243'>What and Where: Side-Decoupled Language-Image Pre-Training</a></td><td>60</td><td>6</td><td>Multimodal</td><td>what과 where를 분리한 token 집합으로 SdLIP encoder를 학습함. 공간 지능과 robotic intelligence 개선을 보고함</td></tr>
<tr><td>86</td><td><a href='https://arxiv.org/abs/2612.00249'>Recoverability-Constrained Reach-Avoid Reinforcement Learning (R3L)</a></td><td>60</td><td>6</td><td>RL</td><td>HJ reach-avoid 복구 가능 집합을 constrained RL에 결합해 safety filter 없이 안전을 유지함. 20% 외란에서 성공률 98.86%이나 시뮬레이션 중심임</td></tr>
<tr><td>87</td><td><a href='https://arxiv.org/abs/2612.00215'>GRAVITY: Physically Grounded Audio-Visual Object Removal</a></td><td>60</td><td>5</td><td>World Model</td><td>Isaac Sim 반사실 쌍으로 물체 제거 후 접촉과 소리까지 생성하는 새 과제와 데이터셋을 제시하며 causal world model 관점에서 의미 있음</td></tr>
<tr><td>88</td><td><a href='https://arxiv.org/abs/2612.00805'>CoIntent: A Mixture of Intent-Skill Experts for Vision-Language Robotic Manipulation</a></td><td>58</td><td>9</td><td>Manipulation</td><td>단일 목표 Intent Skill을 RL로 학습하고 router가 연속 가중치로 섞음. 과제 4개와 단일 정책이고 규모는 작음</td></tr>
<tr><td>89</td><td><a href='https://arxiv.org/abs/2612.01383'>CUE-VLA: Adaptive Reuse and Grounded Refinement for Efficient and Reliable Manipulation</a></td><td>58</td><td>9</td><td>VLA</td><td>VLA query 재사용과 grounded refinement로 지연을 3.2배 줄임. RoboTwin 91%이나 효율 엔지니어링 성격임</td></tr>
<tr><td>90</td><td><a href='https://arxiv.org/abs/2612.01526'>ProLA: Proprioception-Aware Low-Rank Adaptation for Vision-Language-Action Models</a></td><td>58</td><td>9</td><td>VLA</td><td>VLA LoRA에서 proprioception이 거의 쓰이지 않는 문제를 모달리티별 low-rank로 해결함. LIBERO 5.6포인트 개선이고 작은 모듈 성격임</td></tr>
<tr><td>91</td><td><a href='https://arxiv.org/abs/2612.01738'>Validity Matters: Few-Shot Adaptive Curation of Simulation Trajectories for Sim-to-Real Robot Imitation Learning</a></td><td>58</td><td>9</td><td>Manipulation</td><td>sim-to-real 시연 중 replay 유효성이 높은 것을 few-shot으로 골라냄. 4개 과제 개선이나 데이터 선택 성격임</td></tr>
<tr><td>92</td><td><a href='https://arxiv.org/abs/2612.00551'>Plausible Is Not Executable: What Text-to-Motion Metrics Miss on a Simulated Humanoid Robot</a></td><td>58</td><td>8</td><td>Embodied AI</td><td>text-to-motion 지표가 시뮬레이션 휴머노이드 실행 가능성을 예측하는지 7,920개 모션으로 검증함. 평가 분석으로 가치 있으나 sim 한정임</td></tr>
<tr><td>93</td><td><a href='https://arxiv.org/abs/2612.01187'>CoReMem: Coverage-Aware Multi-Resolution Spatial Memory for Vision-Language Navigation</a></td><td>58</td><td>8</td><td>Navigation</td><td>VLN용 coverage 인지 다중 해상도 BEV 공간 메모리임. R2R-CE SR 63.8%이나 기존 구성 요소 조합 성격이 강함</td></tr>
<tr><td>94</td><td><a href='https://arxiv.org/abs/2612.01924'>TeamField: Reinforcement Learning for Humanoid Teams with Cooperative Motion Fields</a></td><td>58</td><td>8</td><td>RL</td><td>휴머노이드 팀을 하나의 강체로 보고 협동 motion field를 주는 RL임. 협업 운반 benchmark도 만드나 시뮬레이션 위주임</td></tr>
<tr><td>95</td><td><a href='https://arxiv.org/abs/2612.02012'>RoboEscape: Generating Verifiable Escape Rooms for Long-Horizon Robot-Use Agents</a></td><td>58</td><td>8</td><td>Embodied AI</td><td>검증 가능한 escape room을 생성해 장기 로봇 agent를 평가함. 기호 계획으로 진행도와 실패를 분석하나 benchmark 성격임</td></tr>
<tr><td>96</td><td><a href='https://arxiv.org/abs/2612.02116'>How Should Robots Act? Evaluating Preference-Aligned Mobile Manipulation</a></td><td>58</td><td>8</td><td>Embodied AI</td><td>모바일 매니퓰레이션에서 과정 수준 사용자 선호 준수를 평가함. 2,600개 궤적 benchmark이고 task formulation이 새로움</td></tr>
<tr><td>97</td><td><a href='https://arxiv.org/abs/2612.02316'>Supervise, Intervene, Improve: Interface Design for Human Oversight of Multiple Autonomous Robot Manipulators</a></td><td>58</td><td>8</td><td>Manipulation</td><td>여러 로봇을 한 명이 감독하며 개입 데이터를 모으는 인터페이스 연구임. 72명 사용자 연구와 개입 데이터 fine-tuning이 있음</td></tr>
<tr><td>98</td><td><a href='https://arxiv.org/abs/2612.02015'>Do Large VLMs Understand Spatial Relations? Benchmarking Omni-relation Spatial Understanding</a></td><td>58</td><td>7</td><td>Embodied AI</td><td>VLM 13개로 모든 유효 공간 관계를 고르는 완전성을 평가함(최고 정확도 33.13%). PEFC reward로 GRPO 개선까지 보여 embodied 공간 추론에 유용함</td></tr>
<tr><td>99</td><td><a href='https://arxiv.org/abs/2612.00957'>RoboSimReady: Can Coding Agents Construct Simulation from Real Observation for Robot Interaction?</a></td><td>58</td><td>7</td><td>Embodied AI</td><td>코딩 agent가 실제 관측에서 시뮬레이션을 만들 수 있는지 평가하는 benchmark임. 최고 43/100으로 격차가 큼</td></tr>
<tr><td>100</td><td><a href='https://arxiv.org/abs/2612.00050'>KV-SLAM: Real-Time SLAM via Flexible KV Caching</a></td><td>58</td><td>6</td><td>3D Vision</td><td>geometry foundation model의 KV cache를 이용한 실시간 monocular dense SLAM으로 로봇 적용성은 있으나 engineering 성격이 강함</td></tr>
<tr><td>101</td><td><a href='https://arxiv.org/abs/2612.01153'>Visual In-Context Reinforcement Learning with General-Purpose Pretrained Regressors</a></td><td>58</td><td>6</td><td>RL</td><td>사전학습 regressor와 Monte Carlo return으로 시각 in-context RL을 하는 단순한 baseline과 context curation이며 RL 관점에서 흥미로우나 게임 위주임</td></tr>
<tr><td>102</td><td><a href='https://arxiv.org/abs/2612.01364'>PersistGS: Persistence-Aware Gaussian Mapping in Changing Environments</a></td><td>58</td><td>6</td><td>3D Vision</td><td>일시적 움직임과 지속적 장면 변화를 구분해 Gaussian map을 갱신하는 online mapping과 데이터셋으로 로봇 장기 지도 유지에 유용함</td></tr>
<tr><td>103</td><td><a href='https://arxiv.org/abs/2612.01946'>ARGO: Agentic Reconstruction of Physics-Grounded Growing Orchards from Videos</a></td><td>58</td><td>6</td><td>3D Vision</td><td>VLM agent와 L-TreeSim 절차 모델로 과수원 영상을 물리 포함 성장 digital twin으로 복원함. 농업 로봇 real-to-sim 목적이 명확하나 평가는 벤치마크 영상 하나임</td></tr>
<tr><td>104</td><td><a href='https://arxiv.org/abs/2612.02329'>PhysGenHOI: Physics-Conditioned Hand--Object Interaction Video Generation</a></td><td>58</td><td>6</td><td>Video</td><td>물리 program과 simulation으로 hand-object 영상을 생성하고 pick-and-place에서 human-robot 영상 쌍을 만듦. 로봇 학습 데이터 활용은 시연 수준임</td></tr>
<tr><td>105</td><td><a href='https://arxiv.org/abs/2612.02382'>Resolving Set-Valued 3D Visual Grounding in 2D with One Vision-Language Model Call</a></td><td>58</td><td>6</td><td>Embodied AI</td><td>name-free 3D visual grounding을 VLM 한 번 호출로 2D에서 해결함. 기능과 공간 관계 기반 지칭이 embodied에 유용함</td></tr>
<tr><td>106</td><td><a href='https://arxiv.org/abs/2612.00948'>Humans in Space: Benchmarking Dynamic Human-Grounded Spatial Reasoning</a></td><td>58</td><td>5</td><td>Embodied AI</td><td>사람 중심 동적 공간 추론 benchmark로 병목이 영상에서 인간 상태 복원임을 진단하여 embodied 공간 추론과 관련 있음</td></tr>
<tr><td>107</td><td><a href='https://arxiv.org/abs/2612.00018'>From Internal Evidence to Behavioral Commitment in Embodied Skill Selection</a></td><td>58</td><td>5</td><td>Embodied AI</td><td>embodied skill 선택에서 내부 증거와 행동 commitment 괴리를 분석, VLM agent 실패 진단과 연결됨</td></tr>
<tr><td>108</td><td><a href='https://arxiv.org/abs/2612.00818'>Honey, I Shrunk the Video Model: Ultra-Low-Memory Perception with Tapped Feature Delays</a></td><td>58</td><td>5</td><td>Video</td><td>AI glasses와 micro-robotics를 겨냥한 초저메모리 비디오 인식, 효율 추론 측면에서 가치 있음</td></tr>
<tr><td>109</td><td><a href='https://arxiv.org/abs/2612.02440'>Unified Multi-view Reconstruction and View Synthesis for Scalable Visual Geometry Learning</a></td><td>58</td><td>4</td><td>3D Vision</td><td>다시점 재구성과 view synthesis를 통합해 supervision 의존을 줄임. 확장 가능한 geometry 학습임</td></tr>
<tr><td>110</td><td><a href='https://arxiv.org/abs/2612.00090'>Chain of Frames Requires Autoregressive Generation</a></td><td>58</td><td>3</td><td>Video</td><td>video model의 chain of frames에 autoregressive 생성이 필요하다는 가설과 통제 실험을 제시하나 장난감 과제(Game of Life)에 한정됨</td></tr>
<tr><td>111</td><td><a href='https://arxiv.org/abs/2612.00814'>What do elite plans tell us? Matched controls for visual world-model planning</a></td><td>56</td><td>7</td><td>World Model</td><td>visual world-model planning에서 frontier ranking이 regression보다 적응 성공률이 낮음(45.6% 대 66.9%)을 matched control로 보임. 부정적 결과를 엄밀히 보고한 planning 분석임</td></tr>
<tr><td>112</td><td><a href='https://arxiv.org/abs/2612.02447'>SpatialPaw: Delegating Spatial Reasoning for Fast, Lightweight Training-Free Agents</a></td><td>56</td><td>5</td><td>Embodied AI</td><td>공간 추론을 위임해 training-free agent를 빠르고 가볍게 만듦. 공간 reasoning 효율 개선임</td></tr>
<tr><td>113</td><td><a href='https://arxiv.org/abs/2612.02040'>Recovering Humans in Context: Joint 4D Scene and Human Body Reconstruction from Monocular Video</a></td><td>56</td><td>4</td><td>3D Vision</td><td>단안 영상에서 4D 장면과 사람 몸을 함께 복원함. 인간-환경 이해에 유용하나 로봇 직접 연결 약함</td></tr>
<tr><td>114</td><td><a href='https://arxiv.org/abs/2612.00926'>TickTac: Long-Context Tactile Diffusion Policy</a></td><td>55</td><td>9</td><td>Manipulation</td><td>압력 센싱을 diffusion policy에 기능 하나씩 넣어 효과를 분리함. 그립 제어와 장기 pressure encoder 결과가 있으나 과제가 단순함</td></tr>
<tr><td>115</td><td><a href='https://arxiv.org/abs/2612.01027'>AlignVLA: Action and Progress Alignment for Robust Vision-Language-Action Models</a></td><td>55</td><td>9</td><td>VLA</td><td>교란 종류에 따라 action과 progress 일관성을 선택 적용해 VLA를 견고하게 함. 아이디어는 합리적이나 기존 방법 대비 개선 폭이 불확실함</td></tr>
<tr><td>116</td><td><a href='https://arxiv.org/abs/2612.01678'>LocoMan: A Large-Scale Dataset and Benchmark for Whole-Body Humanoid Loco-Manipulation</a></td><td>55</td><td>9</td><td>Manipulation</td><td>휴머노이드 loco-manipulation 데이터셋 121개 과제와 42시간 규모임. 규모는 크나 데이터와 benchmark 성격임</td></tr>
<tr><td>117</td><td><a href='https://arxiv.org/abs/2612.01851'>SAGE-LabBench: A Hierarchical Benchmark for Bimanual Manipulation in Scientific Laboratory Workflows</a></td><td>55</td><td>9</td><td>Manipulation</td><td>실험실 자동화용 양손 실로봇 benchmark와 VLA와 WAM 통합 인프라임. 장기 과제 최고 56.3%로 격차를 보이나 benchmark 성격임</td></tr>
<tr><td>118</td><td><a href='https://arxiv.org/abs/2612.00997'>SpikeFlowVLA: Vision-Language-Action Modeling with Logic-Gated Spiking Flow Matching</a></td><td>55</td><td>8</td><td>VLA</td><td>binary spiking flow matching head로 VLA 에너지를 줄임. LIBERO 97.2%와 실제 휴머노이드 과제를 보이나 효율 위주임</td></tr>
<tr><td>119</td><td><a href='https://arxiv.org/abs/2612.01021'>UAV-ON 2.0: Towards Realistic Aerial Object-Goal Navigation</a></td><td>55</td><td>8</td><td>Navigation</td><td>가림과 이동 표적을 포함한 항공 ObjectNav benchmark임. 실행 인지 평가가 유용하나 baseline 평가 위주임</td></tr>
<tr><td>120</td><td><a href='https://arxiv.org/abs/2612.01147'>ReGeoVLN: Reliability-Guided Geometric State Learning for Vision-Language Navigation</a></td><td>55</td><td>8</td><td>Navigation</td><td>VLN에서 행동에 따른 기하 상태 변화를 신뢰도 가중 loss로 학습함. R2R-CE와 RxR-CE 개선이나 소규모 모듈 추가 성격임</td></tr>
<tr><td>121</td><td><a href='https://arxiv.org/abs/2612.01475'>PersonaRobotBench: A Benchmark for User-Preference Inference and Personalized Robot Execution</a></td><td>55</td><td>8</td><td>Embodied AI</td><td>사용자 선호 추론과 개인화 실행 benchmark임. 추론과 실행 실패를 분리해 진단하는 설계가 좋으나 시뮬레이션 한정임</td></tr>
<tr><td>122</td><td><a href='https://arxiv.org/abs/2612.02168'>Persistent Belief Filtering for Proprioceptive Humanoid Locomotion over Structured Terrain</a></td><td>55</td><td>8</td><td>RL</td><td>proprioception만으로 지형 belief를 지속 갱신하는 휴머노이드 보행임. 계단과 경사 실기 검증이나 구조화된 지형에 한정됨</td></tr>
<tr><td>123</td><td><a href='https://arxiv.org/abs/2612.02194'>ReDexT: Training Diversity Improves Residual Policy Generalization for Dexterous Retargeting</a></td><td>55</td><td>8</td><td>Manipulation</td><td>dexterous retargeting용 residual 정책에서 학습 다양성이 일반화를 높임. 제로샷 56.12%로 기존 대비 개선 폭이 작음</td></tr>
<tr><td>124</td><td><a href='https://arxiv.org/abs/2612.00517'>AdjointMimic: Hybrid Physics-Neural Adjoints for Generalizable Musculoskeletal Motion Imitation</a></td><td>55</td><td>7</td><td>RL</td><td>근골격 휴머노이드 모방에서 물리 Jacobian과 신경 residual을 섞은 adjoint 방법임. 일반화 성공률 159% 개선하나 특수 플랫폼임</td></tr>
<tr><td>125</td><td><a href='https://arxiv.org/abs/2612.01619'>When Safety Certificates Become Attack Guides: Visual Attacks on Perception-Based Controllers</a></td><td>55</td><td>7</td><td>Robotics</td><td>CBF safety certificate를 이용해 시각 기반 제어기를 공격하는 SBA임. 취약점 식별과 이론 bound가 있으나 실험 환경이 단순함</td></tr>
<tr><td>126</td><td><a href='https://arxiv.org/abs/2612.00730'>Metric Depth Extrapolation Beyond Sensing Range via Boundary-Referenced Geometric Transport</a></td><td>55</td><td>6</td><td>3D Vision</td><td>센서 범위 밖 metric depth 외삽 문제를 새로 정식화하고 경계 기준 좌표로 푸는 모바일 로봇 인식 기여이나 실내 소규모 검증임</td></tr>
<tr><td>127</td><td><a href='https://arxiv.org/abs/2612.00042'>Knowing When You Do Not Know: Sequential Map-Anchored Visual Localization for GNSS-Denied UAV Flight</a></td><td>55</td><td>5</td><td>Navigation</td><td>위성지도 매칭과 VO를 particle filter로 묶고 매칭 실패를 예측하는 점이 실용적이며 부정적 결과 보고도 좋으나 novelty는 제한적임</td></tr>
<tr><td>128</td><td><a href='https://arxiv.org/abs/2612.01144'>FastCWM: Streaming Code World Models That Learn from Their Own Renders</a></td><td>55</td><td>5</td><td>World Model</td><td>code world model이 렌더 피드백으로 스스로 학습하고 streaming 편집을 지원하는 구조이나 강체 시뮬레이션 영상 한정임</td></tr>
<tr><td>129</td><td><a href='https://arxiv.org/abs/2612.01487'>Unified 4D Reconstructor: Feed-Forward Dynamic Scene Reconstruction from Monocular Video with State Space Models</a></td><td>55</td><td>5</td><td>3D Vision</td><td>깊이, 카메라, flow, 분할을 한 번에 예측하는 feed-forward 4D 재구성으로 state space layer를 써 긴 영상을 처리하나 통합 baseline 성격이 강함</td></tr>
<tr><td>130</td><td><a href='https://arxiv.org/abs/2612.01612'>Used Is Not READ: Testing LiDAR and Radar Grounding in Driving VLMs</a></td><td>55</td><td>5</td><td>Multimodal</td><td>주행 VLM이 LiDAR와 radar 값을 실제로 읽는지 교체와 삭제 실험으로 검증하는 분석으로 센서 grounding 진단 관점이 좋음</td></tr>
<tr><td>131</td><td><a href='https://arxiv.org/abs/2612.02443'>4DAnything: Generalizable Feed-Forward 4D Reconstruction In-The-Wild</a></td><td>55</td><td>4</td><td>3D Vision</td><td>야외 영상에서 4D 물체를 feed-forward로 복원함. 일반화는 좋으나 로봇 직접 연결은 약함</td></tr>
<tr><td>132</td><td><a href='https://arxiv.org/abs/2612.01875'>Time-Reversal On-Policy Distillation for Video LLMs</a></td><td>55</td><td>3</td><td>Video</td><td>시간 반전을 counterfactual supervision으로 써 Video-LLM의 시간 방향 구분을 개선함. 아이디어는 새로우나 로봇 적용은 없음</td></tr>
<tr><td>133</td><td><a href='https://arxiv.org/abs/2612.01242'>Imagine, Don&#x27;t Narrate: The Generative Bottleneck in World Models of Interaction Dynamics</a></td><td>55</td><td>2</td><td>World Model</td><td>text 생성 대신 latent를 예측하는 Social-JEPA가 rollout을 1000배 이상 빠르게 하며 예측도 높임, 대화 도메인이라 로봇 연결은 간접적임</td></tr>
<tr><td>134</td><td><a href='https://arxiv.org/abs/2612.02403'>DominoPlanner: Making Physical Dynamics Programmable in Video Generation</a></td><td>54</td><td>4</td><td>Video</td><td>계획을 코드 도구 실행으로 검증해 인과 연쇄 사건이 있는 물리 영상을 생성함. 물리 추론을 정책 형태로 학습하나 로봇 연결은 간접적임</td></tr>
<tr><td>135</td><td><a href='https://arxiv.org/abs/2612.00968'>MoK: A Mixture of Koopman Operators for Learning Visuomotor Policies</a></td><td>52</td><td>8</td><td>Manipulation</td><td>Koopman 연산자 mixture로 visuomotor 정책을 선형 latent에서 구현하고 수축 bound를 줌. 아이디어는 신선하나 실험이 제한적임</td></tr>
<tr><td>136</td><td><a href='https://arxiv.org/abs/2612.01696'>PoolBot: A Humanoid Robot for Playing Complete Racks of Pool</a></td><td>52</td><td>8</td><td>RL</td><td>휴머노이드가 걸으며 당구 전체 rack을 치는 계층 시스템임. 시뮬레이션 한정이고 실기 결과가 없음</td></tr>
<tr><td>137</td><td><a href='https://arxiv.org/abs/2612.02100'>UnloadBench: A Closed-Loop, Ground-Truth-Free Benchmark for Robotic Truck Unloading and Depalletizing</a></td><td>52</td><td>8</td><td>Manipulation</td><td>트럭 하역 폐루프 benchmark와 dual world model임. 시스템 전체 평가가 현실적이나 산업 도메인 한정임</td></tr>
<tr><td>138</td><td><a href='https://arxiv.org/abs/2612.02385'>Can the General Public Teach Robots Using Vision-Language-Action Models? A Study on the Utility of VLAs and Data Collection Interfaces for Diverse User Populations</a></td><td>52</td><td>7</td><td>VLA</td><td>일반인이 VLA로 로봇을 가르칠 수 있는지 사용자 연구함. 36명 규모의 HRI 연구이고 방법 기여는 아님</td></tr>
<tr><td>139</td><td><a href='https://arxiv.org/abs/2612.01597'>CurbDrive: Curbing Residual Perturbation via Late-Stage Bounded Reliability Fusion for Safe End-to-End Driving</a></td><td>52</td><td>6</td><td>Embodied AI</td><td>frozen end-to-end 주행 planner에 후반 계층 bounded fusion 안전 adapter를 붙여 Bench2Drive를 올리나 주행 특화 engineering임</td></tr>
<tr><td>140</td><td><a href='https://arxiv.org/abs/2612.01352'>CoMeT-VLA: Towards Compact Driving Decisions through Trajectory Feedback</a></td><td>52</td><td>6</td><td>VLA</td><td>주행 VLA의 언어 정책을 궤적 feedback GRPO로 후처리함. 추론 4.56배 가속이나 주행 한정임</td></tr>
<tr><td>141</td><td><a href='https://arxiv.org/abs/2612.00384'>Physical Coding for Brownfield Laboratory Automation with Multi-Modal Agentic Mobile AI Robot</a></td><td>52</td><td>6</td><td>Embodied AI</td><td>기존 실험실에 mobile 로봇 agent를 얹는 자동화 시스템, 시스템 통합 위주이고 학습적 novelty 제한적임</td></tr>
<tr><td>142</td><td><a href='https://arxiv.org/abs/2612.00716'>EvoGauss: A Multimodal Structured Gaussian Evolution World Model For Occupancy Forecasting and Planning</a></td><td>52</td><td>5</td><td>World Model</td><td>Gaussian 기반 occupancy world model로 예측과 planning을 묶으나 자율주행 benchmark 개선 중심임</td></tr>
<tr><td>143</td><td><a href='https://arxiv.org/abs/2612.00896'>Recognition Gains, Compositional Gaps: Rethinking Spatial Reasoning in Vision-Language Models</a></td><td>52</td><td>5</td><td>Embodied AI</td><td>공간 인식과 구성적 추론 사이의 격차를 14개 과제로 진단하는 benchmark로 embodied spatial reasoning에 관련되나 평가 위주임</td></tr>
<tr><td>144</td><td><a href='https://arxiv.org/abs/2612.02450'>RoCoCo: Role-Controllable Co-Generation of Video and 3D Motion for Two-Person Interactions</a></td><td>52</td><td>5</td><td>Video</td><td>두 사람 상호작용의 영상과 3D 동작을 함께 생성함. humanoid 제어 데이터와 이어질 수 있음</td></tr>
<tr><td>145</td><td><a href='https://arxiv.org/abs/2612.01184'>PGGR-Splat: Differentiable Polarization Guidance for Feed-Forward Gaussian Geometry Refinement</a></td><td>52</td><td>4</td><td>3D Vision</td><td>frozen feed-forward 3DGS에 편광 gradient로 test-time 기하 보정을 하는 점이 흥미로우나 편광 데이터 의존성이 큼</td></tr>
<tr><td>146</td><td><a href='https://arxiv.org/abs/2612.01396'>Epistemically Gated Chrono-Topological Visual Memory for Physical-World Multimodal Reasoning</a></td><td>52</td><td>4</td><td>Multimodal</td><td>VPR 검색을 시간-위상 memory와 신뢰 gate로 재구성해 MLLM 추론을 돕는 방법으로 memory 관점은 있으나 VQA 평가 위주임</td></tr>
<tr><td>147</td><td><a href='https://arxiv.org/abs/2612.01792'>TransLayers: Video Layered Depth Recovery in Transparent Scenes</a></td><td>52</td><td>4</td><td>3D Vision</td><td>Video Layered Depth Recovery를 새 문제로 정의하고 데이터셋과 video diffusion 모델을 제시함. 투명 물체 조작에 유용하나 로봇 검증은 없음</td></tr>
<tr><td>148</td><td><a href='https://arxiv.org/abs/2612.02105'>Benchmarking Corruption Robustness for Feed-forward 3D Reconstruction Models</a></td><td>52</td><td>4</td><td>3D Vision</td><td>Degrade3D로 feed-forward 3D 모델의 열화 강건성을 평가해 confidence 신뢰성 저하와 복원 전처리의 역효과를 보임. 실사용 진단에 유용함</td></tr>
<tr><td>149</td><td><a href='https://arxiv.org/abs/2612.00609'>Trivialized Generative Models on Lie Groups</a></td><td>52</td><td>4</td><td>Generative</td><td>Lie algebra 경로를 학습해 compact와 non-compact Lie group에서 생성함. 실제 로봇 grasp 생성도 평가해 pose 생성에 유용함</td></tr>
<tr><td>150</td><td><a href='https://arxiv.org/abs/2612.00098'>EvoMA: Evolving Entity Memory Agent for Consistent Long Video Generation</a></td><td>52</td><td>3</td><td>Video</td><td>장기 영상 생성용 entity memory agent를 RL로 학습하는 구조로 memory 아이디어는 흥미로우나 로봇과는 간접적임</td></tr>
<tr><td>151</td><td><a href='https://arxiv.org/abs/2612.01677'>Anisotropic Stochasticity for Inference-Time Scaling of Flow Models</a></td><td>52</td><td>3</td><td>Generative</td><td>flow model inference-time scaling에서 anisotropic noise로 탐색 효율을 높임. offline RL 실험도 있으나 로봇 직접 검증은 없음</td></tr>
<tr><td>152</td><td><a href='https://arxiv.org/abs/2612.01503'>DC-Bench: Does Agent Memory Keep What Decisions Depend On?</a></td><td>52</td><td>3</td><td>Embodied AI</td><td>agent memory가 결정에 필요한 정보를 보존하는지 평가, robot memory와 개념적 연결 있음</td></tr>
<tr><td>153</td><td><a href='https://arxiv.org/abs/2612.01732'>VideoCoEvo: Co-Evolving Diagnostic Policies and Solver Harnesses for Long-Video Understanding</a></td><td>52</td><td>2</td><td>Video</td><td>긴 비디오 이해를 위한 진단 policy와 solver 공진화, 로봇 연결 약함</td></tr>
<tr><td>154</td><td><a href='https://arxiv.org/abs/2612.01870'>ReBranch: Self-Evolving Agents through Retrospective Branching</a></td><td>52</td><td>2</td><td>RL</td><td>실패 trajectory 분기 재시도 self-evolving agent, failure recovery 개념과 연결되나 LLM agent임</td></tr>
<tr><td>155</td><td><a href='https://arxiv.org/abs/2612.02295'>SkillVec: Extracting Composable Skills via Weight-Space Editing</a></td><td>52</td><td>1</td><td>NLP</td><td>weight-space editing으로 composable skill 추출, 로봇 skill 합성과 개념적 유사성 있으나 LLM 한정임</td></tr>
<tr><td>156</td><td><a href='https://arxiv.org/abs/2612.01015'>Inference-time noise as a control axis for frozen diffusion models</a></td><td>52</td><td>1</td><td>Generative</td><td>frozen diffusion의 inference-time noise를 제어 축으로 제안, 일반 생성 모델 도구로 policy에 적용 가능성 있음</td></tr>
<tr><td>157</td><td><a href='https://arxiv.org/abs/2612.00188'>Towards Adaptive Whole-Body Control for Humanoid Loco-Manipulation of Coupled Loads</a></td><td>50</td><td>8</td><td>Manipulation</td><td>휴머노이드가 결합 하중을 끌며 걷는 loco-manipulation을 시뮬레이션에서 분석함. 변수 통제는 좋으나 sim 한정임</td></tr>
<tr><td>158</td><td><a href='https://arxiv.org/abs/2612.00981'>Bounded Reflexes Below the Policy: Robust Grasping with Less Motor Heat</a></td><td>50</td><td>8</td><td>Manipulation</td><td>정책 아래에 경계가 있는 reflex 계층을 두어 모터 열을 줄임. 사전 등록 시뮬레이션이나 실기 검증이 없음</td></tr>
<tr><td>159</td><td><a href='https://arxiv.org/abs/2612.01180'>LumiBench: Benchmarking Illumination Robustness in Robotic Manipulation Policies</a></td><td>50</td><td>8</td><td>Manipulation</td><td>조명 변화 메커니즘별 manipulation 정책 robustness 진단 benchmark임. 정책 5종과 실제 조명 실험이 있으나 benchmark 성격임</td></tr>
<tr><td>160</td><td><a href='https://arxiv.org/abs/2612.01281'>HarnessNav-0: A Generalizable Agentic Framework for Interactive Vision-Language Navigation</a></td><td>50</td><td>8</td><td>Navigation</td><td>에이전트-스킬-로봇 계층의 interactive VLN 프레임워크임. 성공률 34.1%로 절대 수준이 낮고 시스템 조합 성격임</td></tr>
<tr><td>161</td><td><a href='https://arxiv.org/abs/2612.02179'>LiRA-Bench: Fine-Grained Evaluation of Lighting Robustness and Augmentation for Robotic Manipulation</a></td><td>50</td><td>8</td><td>Manipulation</td><td>조명 요인 31가지의 robustness와 augmentation 효과를 평가하는 benchmark임. 진단은 세밀하나 LumiBench와 유사한 benchmark 성격임</td></tr>
<tr><td>162</td><td><a href='https://arxiv.org/abs/2612.02001'>Can Policy Structure Compensate for Simplified Training Environments in Autonomous Driving?</a></td><td>50</td><td>7</td><td>RL</td><td>학습된 CEM 궤적 최적화 정책을 직선 도로 시뮬레이터에서만 학습해 CARLA에 전이함. privileged 입력이 전제임</td></tr>
<tr><td>163</td><td><a href='https://arxiv.org/abs/2612.01472'>Explaining Knowledge Utilization in Heterogeneous GNNs for 3D Semantic Scene Graphs</a></td><td>50</td><td>6</td><td>Embodied AI</td><td>3D scene graph용 heterogeneous GNN이 지식 그래프를 실제로 쓰는지 XAI로 진단함. 흥미로우나 설명 평가에 그침</td></tr>
<tr><td>164</td><td><a href='https://arxiv.org/abs/2612.01252'>DriveEL: Learning to Drive from Experience</a></td><td>50</td><td>5</td><td>RL</td><td>자기 주행 경험에서 원칙을 추출해 policy에 내재화하는 학습 틀이나 NAVSIM 점수 개선 중심임</td></tr>
<tr><td>165</td><td><a href='https://arxiv.org/abs/2612.00011'>Safe Multi-Agent Spacecraft Docking with Control Barrier Functions and Reinforcement Learning</a></td><td>50</td><td>5</td><td>RL</td><td>CBF safety filter와 MAPPO로 9기 CubeSat 도킹 성공률 99.54%, 충돌 0을 달성함. 안전 필터와 학습 정책 결합이 좋으나 시뮬레이션 한정임</td></tr>
<tr><td>166</td><td><a href='https://arxiv.org/abs/2612.00753'>Splatting the Invisible: Geometry and Appearance Scene Completion from Sparse Views</a></td><td>50</td><td>4</td><td>3D Vision</td><td>희소 시점에서 Gaussian VAE와 flow로 3D에서 직접 scene completion을 수행하는 방법이며 representation은 새로우나 로봇 연결은 간접적임</td></tr>
<tr><td>167</td><td><a href='https://arxiv.org/abs/2612.00772'>When the Trace Is the Memory: Revising Stale Visual Reasoning Without Forgetting</a></td><td>50</td><td>4</td><td>Multimodal</td><td>갱신된 프레임에 대해 오래된 reasoning trace를 선택적으로 고치는 training-free 방법으로 memory 갱신 관점에서 관련 있으나 평가가 한정적임</td></tr>
<tr><td>168</td><td><a href='https://arxiv.org/abs/2612.00823'>Rev3R: The Geometry of Native Corrections in Frozen Feed-forward 3D Models</a></td><td>50</td><td>4</td><td>3D Vision</td><td>frozen feed-forward 3D 모델에 test-time 입력 보정을 적용하고 출력 간 일관성이 합성되지 않음을 분석하여 test-time optimization 관점이 흥미로움</td></tr>
<tr><td>169</td><td><a href='https://arxiv.org/abs/2612.00946'>Singular Value Decomposition for Visual Geometry Model Compression</a></td><td>50</td><td>4</td><td>3D Vision</td><td>VGGT 등 visual geometry 모델을 입력 적응형 SVD로 30% 이상 경량화하는 training-free 효율화로 실용적이나 압축 기법임</td></tr>
<tr><td>170</td><td><a href='https://arxiv.org/abs/2612.01461'>EgoSOS: Benchmarking Streaming Off-Screen Sound Understanding for Proactive Egocentric Assistants</a></td><td>50</td><td>4</td><td>Multimodal</td><td>egocentric 화면 밖 소리 이해와 능동 알림 benchmark로 지각과 결정을 분리해 진단하나 benchmark 기여임</td></tr>
<tr><td>171</td><td><a href='https://arxiv.org/abs/2612.02454'>GaussianDiT: 3D Gaussian Scene Generation with Spatial Latent Diffusion</a></td><td>50</td><td>4</td><td>3D Vision</td><td>공간 latent diffusion으로 3D Gaussian 장면을 생성함. 시뮬레이션 환경 생성에 쓸 수 있음</td></tr>
<tr><td>172</td><td><a href='https://arxiv.org/abs/2612.00484'>Order Sensitivity in Multiview Diffusion Models for Set-Novel View Synthesis</a></td><td>50</td><td>3</td><td>3D Vision</td><td>multiview diffusion의 입력 순서 민감도를 밝히고 training-free 재정렬로 개선하여 평가 관점에서 유익하나 범위가 NVS에 한정됨</td></tr>
<tr><td>173</td><td><a href='https://arxiv.org/abs/2612.00589'>VERVE: Verified Visual Search</a></td><td>50</td><td>3</td><td>Multimodal</td><td>visual search가 대상 부재 시 hallucination하는 문제를 진단하고 GRPO로 검증을 학습시켜 perception 검증 관점에서 유익함</td></tr>
<tr><td>174</td><td><a href='https://arxiv.org/abs/2612.01465'>Memoria: Memory-Augmented Test-Time Prompt Repair for Compositional Video Generation</a></td><td>50</td><td>3</td><td>Video</td><td>실패 진단 경험을 memory로 쌓아 prompt를 고치는 test-time 방식이 흥미로우나 T2V 응용에 한정됨</td></tr>
<tr><td>175</td><td><a href='https://arxiv.org/abs/2612.01998'>GOCS: Gradient Backpropagation of One Chunk is All You Need for Streaming Video Generation</a></td><td>50</td><td>3</td><td>Video</td><td>streaming 비디오 생성의 on-policy 학습을 한 chunk 역전파로 줄임. world model 학습 효율에 응용 여지가 있음</td></tr>
<tr><td>176</td><td><a href='https://arxiv.org/abs/2612.01258'>MOV-Evol: Evolving Procedural Memory for Agents Through Maturation, Orchestration, and Valuation</a></td><td>50</td><td>3</td><td>Embodied AI</td><td>ALFWorld 포함 agent procedural memory 진화, memory 주제와 간접 연결됨</td></tr>
<tr><td>177</td><td><a href='https://arxiv.org/abs/2612.02432'>OpenEmbed: A Family of Frontier Multimodal Embedding Models with Open Data, Code, and Weights</a></td><td>50</td><td>1</td><td>Multimodal</td><td>데이터, 코드, 가중치를 모두 공개한 멀티모달 embedding 모델임. 자원 기여가 크나 로봇 무관함</td></tr>
<tr><td>178</td><td><a href='https://arxiv.org/abs/2612.00550'>Native Compressed Attention: Trainable Attention with Non-Uniform KV Compression</a></td><td>50</td><td>1</td><td>NLP</td><td>학습 가능한 비균일 KV 압축 attention, 효율 추론 측면은 있으나 로봇 직접 연관 약함</td></tr>
<tr><td>179</td><td><a href='https://arxiv.org/abs/2612.01459'>CoRe: Cooperative Refresh Games for Contact-Rich Visual Manipulation</a></td><td>48</td><td>7</td><td>Manipulation</td><td>관측 refresh 선택을 cooperative game으로 학습함. 자원 제약 지각에 초점이 있으나 설정이 특수함</td></tr>
<tr><td>180</td><td><a href='https://arxiv.org/abs/2612.02311'>Risk-Aware Off-Road Obstacle Avoidance With Coherent Gaussian-Process Sampling</a></td><td>48</td><td>6</td><td>Control</td><td>GP posterior 함수 샘플링을 일관되게 쓰는 CVaR MPPI임. 오프로드 제어 개선이고 시뮬레이션 평가임</td></tr>
<tr><td>181</td><td><a href='https://arxiv.org/abs/2612.00943'>Spike and Stop Early: Neuromorphic-Friendly End-to-End Driving with Risk-Aware Adaptive Ticks</a></td><td>48</td><td>5</td><td>RL</td><td>spiking 기반 end-to-end 주행에서 risk 기반 adaptive tick으로 에너지를 줄이며 closed-loop를 평가하나 성능은 TransFuser 수준에 그침</td></tr>
<tr><td>182</td><td><a href='https://arxiv.org/abs/2612.01672'>AeroOcc: Geometry-Aware 4D Occupancy Generation for Aerial World Modeling</a></td><td>48</td><td>5</td><td>World Model</td><td>UAV용 4D occupancy 생성 benchmark와 기하 적응 구조로 aerial world model 기초를 제공하나 무조건 생성 시뮬레이션 데이터 중심임</td></tr>
<tr><td>183</td><td><a href='https://arxiv.org/abs/2612.00190'>Large Language and Vision-Language Models as World Models: A Survey</a></td><td>48</td><td>5</td><td>World Model</td><td>LLM/VLM world model survey로 embodied robotics 응용을 포함함. 하이브리드 구조 필요성을 결론으로 제시하나 새 방법은 없음</td></tr>
<tr><td>184</td><td><a href='https://arxiv.org/abs/2612.00448'>Model Completed Anchored Q Iteration: Value Iteration on a Learned Local Model for Input Constrained Control</a></td><td>48</td><td>5</td><td>RL</td><td>학습된 local model 위 value iteration으로 입력 제약 제어를 안정화함. 저차원 plant 한정이라 규모가 작음</td></tr>
<tr><td>185</td><td><a href='https://arxiv.org/abs/2612.01501'>Stereo Geometry Transformer</a></td><td>48</td><td>4</td><td>3D Vision</td><td>large transformer stereo matching 확장과 loss 개선으로 zero-shot 성능이 좋으나 scale-up 성격임</td></tr>
<tr><td>186</td><td><a href='https://arxiv.org/abs/2612.00538'>Contract-enabled Communication for Safe Multi-Agent Reinforcement Learning</a></td><td>48</td><td>4</td><td>RL</td><td>통신 제한 Dec-POMDP에서 contract 기반 safe MARL임. 다중 로봇 협력에 관련되나 설정이 추상적임</td></tr>
<tr><td>187</td><td><a href='https://arxiv.org/abs/2612.02347'>Beyond the Average Velocity: Temporal Moments and a Legendre View of MeanFlow</a></td><td>48</td><td>4</td><td>Generative</td><td>MeanFlow를 시간 moment와 Legendre 기저로 확장함. 이론은 흥미로우나 검증이 MNIST에 그치고 이득이 작음</td></tr>
<tr><td>188</td><td><a href='https://arxiv.org/abs/2612.00865'>ManyBody: Towards Physics in Body-Aware Text-to-Motion Generation</a></td><td>48</td><td>3</td><td>Generative</td><td>체형별 근골격 아바타 motion 데이터셋과 물리 metric을 제시하며 text-to-motion의 물리 접지에 관련되나 로봇 제어와는 간접적임</td></tr>
<tr><td>189</td><td><a href='https://arxiv.org/abs/2612.00990'>Adaptive Token Allocation for Long Video Understanding</a></td><td>48</td><td>3</td><td>Video</td><td>long-video 이해를 frame별 token 할당 문제로 정식화하고 submodular로 푸는 효율적 추론 기법임</td></tr>
<tr><td>190</td><td><a href='https://arxiv.org/abs/2612.01766'>Measured Once: How Far Do Visual-Token Reduction Speedups Travel Across Hardware?</a></td><td>48</td><td>3</td><td>Multimodal</td><td>visual token reduction 7개 방법을 Jetson 등 여러 하드웨어에서 재측정해 보고된 속도 이득의 재현성을 검증함. edge 배포에 유용한 실증 분석임</td></tr>
<tr><td>191</td><td><a href='https://arxiv.org/abs/2612.02234'>ENACT: Single-Image Human-Scene Interaction Motion from Language via Foundation-Model Orchestration</a></td><td>48</td><td>3</td><td>Generative</td><td>단일 이미지와 언어로 인간-장면 상호작용 동작을 foundation model 조합으로 생성함. 로봇 연결은 간접적임</td></tr>
<tr><td>192</td><td><a href='https://arxiv.org/abs/2612.02267'>VersoGS: Editing the Hidden Side of a 3D Gaussian Scene from a Single Image</a></td><td>48</td><td>3</td><td>3D Vision</td><td>3DGS 장면 뒷면을 단일 이미지로 편집함. 편집 도구 성격이 강함</td></tr>
<tr><td>193</td><td><a href='https://arxiv.org/abs/2612.01269'>TARS: Transferable Assembly of Reusable Subtasks via Reinforcement Learning</a></td><td>48</td><td>3</td><td>RL</td><td>RL로 VLM이 검증 가능한 subtask를 조립하게 함. segmentation, counting, spatial VQA 전이만 평가하고 로봇 실험은 없음</td></tr>
<tr><td>194</td><td><a href='https://arxiv.org/abs/2612.01017'>Proact-VL2: Reinforcement Learning for Open-Ended Proactive Real-Time Streaming Interaction</a></td><td>48</td><td>3</td><td>Video</td><td>스트리밍 proactive 상호작용 RL, 게임 co-watching 도메인임</td></tr>
<tr><td>195</td><td><a href='https://arxiv.org/abs/2612.02373'>Cognitive Map as Reference Path Measure: The Hippocampus as a Schrödinger Bridge Sampler</a></td><td>48</td><td>3</td><td>Navigation</td><td>hippocampus를 Schrodinger bridge sampler로 해석한 cognitive map, 이론 신경과학 중심임</td></tr>
<tr><td>196</td><td><a href='https://arxiv.org/abs/2612.01558'>Paintscope: Every Layer Holds a Picture</a></td><td>48</td><td>2</td><td>Multimodal</td><td>공유 가중치 생성기로 VLM 중간 층 표현을 그림으로 읽어내는 interpretability 도구로 아이디어는 참신하나 로봇과 거리가 멈</td></tr>
<tr><td>197</td><td><a href='https://arxiv.org/abs/2612.00802'>World Decision Model: Decision-Aware World Modeling for Reliable Long-Horizon Agents</a></td><td>48</td><td>2</td><td>World Model</td><td>장기 agent의 결정 인지 world modeling, 코딩/computer-use 도메인이라 로봇 연결 약함</td></tr>
<tr><td>198</td><td><a href='https://arxiv.org/abs/2612.01762'>TraceFaith: Evaluating Behavioral Dependence on Multimodal Reasoning Traces</a></td><td>48</td><td>1</td><td>Multimodal</td><td>VLM 추론 trace에 대한 행동 의존성 평가, 로봇 연결 약함</td></tr>
<tr><td>199</td><td><a href='https://arxiv.org/abs/2612.00565'>Policy-Constrained Causal Repair for Tool-Using Agents</a></td><td>48</td><td>1</td><td>NLP</td><td>tool 사용 agent의 정책 제약 인과 repair, failure recovery 개념과 간접 연결됨</td></tr>
<tr><td>200</td><td><a href='https://arxiv.org/abs/2612.02313'>When Does Feedback Help? Evaluating Feedback for Iterative Refinement in Coding Agents</a></td><td>48</td><td>1</td><td>AI</td><td>coding agent 반복 refinement에서 feedback 유형 평가, language feedback 주제와 간접 연결됨</td></tr>
<tr><td>201</td><td><a href='https://arxiv.org/abs/2612.02003'>RIVEN: Reaction Intent Vector and Evidence Network for Egocentric Reaction Motion Generation</a></td><td>47</td><td>4</td><td>Video</td><td>egocentric 시점의 반응 동작 생성임. 의도 예측 측면은 있으나 로봇 적용은 약함</td></tr>
<tr><td>202</td><td><a href='https://arxiv.org/abs/2612.02370'>Controlled Attribution for Selective Visual Reinspection in Multimodal LLMs</a></td><td>47</td><td>3</td><td>Multimodal</td><td>선택적 시각 재검사의 이득을 matched control로 분리한 통제 연구임. localization이 병목임을 보이나 로봇 적용은 없음</td></tr>
<tr><td>203</td><td><a href='https://arxiv.org/abs/2612.00480'>Learning to Redirect and Stop: Self-Teaching Control for Reasoning Models</a></td><td>47</td><td>1</td><td>RL</td><td>추론 모델 redirect/stop 자기 교사 제어, 로봇과 무관함</td></tr>
<tr><td>204</td><td><a href='https://arxiv.org/abs/2612.00694'>Instability of Meta-Learning Intrinsic Rewards for Policy Gradient Reinforcement Learning</a></td><td>46</td><td>4</td><td>RL</td><td>meta-learned intrinsic reward의 불안정성을 분석함. RL 학습 안정성에 유용하나 부정적 결과 위주임</td></tr>
<tr><td>205</td><td><a href='https://arxiv.org/abs/2612.00191'>Scaling Proactive Compute: When Agents Anticipate the Task</a></td><td>46</td><td>1</td><td>NLP</td><td>과제 도착 전 proactive compute를 새 스케일링 축으로 제시하고 15배 큰 test budget에 해당하는 이득을 보임, 로봇과는 무관함</td></tr>
<tr><td>206</td><td><a href='https://arxiv.org/abs/2612.01746'>Agentic AI for Long-Horizon Robotic Tasks: A Qualitative Comparison of Design Approaches</a></td><td>45</td><td>8</td><td>Embodied AI</td><td>agentic 로봇 프레임워크 21개의 정성 비교 분석임. 평가 프로토콜 제안은 유용하나 새 실험은 없음</td></tr>
<tr><td>207</td><td><a href='https://arxiv.org/abs/2612.01806'>Trailblazer: Speculative Trajectory Decoding for Faster Autoregressive Driving VLAs</a></td><td>45</td><td>5</td><td>VLA</td><td>주행 VLA의 speculative trajectory decoding임. 2.17-2.89배 가속하나 주행 특화 엔지니어링임</td></tr>
<tr><td>208</td><td><a href='https://arxiv.org/abs/2612.01161'>Booster++: Structured Context Learning for Local Descriptor Enhancement</a></td><td>45</td><td>4</td><td>3D Vision</td><td>local descriptor를 경량 enhancement하는 방법으로 SLAM과 매칭에 쓸 수 있으나 incremental임</td></tr>
<tr><td>209</td><td><a href='https://arxiv.org/abs/2612.01249'>Code World Models: Architectures, Capabilities, and Evaluation</a></td><td>45</td><td>4</td><td>World Model</td><td>code world model을 역할별로 정리한 survey로 구조화는 유용하나 새 방법이나 실험이 없음</td></tr>
<tr><td>210</td><td><a href='https://arxiv.org/abs/2612.01195'>Joint Adversarial-Reactive Diffusion for Safety-Critical Scenario Generation</a></td><td>45</td><td>4</td><td>Autonomous Driving</td><td>적대 행동과 회피 반응을 함께 생성하는 diffusion 시나리오 생성임. 자율주행 한정이고 planner 개선 근거는 있음</td></tr>
<tr><td>211</td><td><a href='https://arxiv.org/abs/2612.00402'>MELT: Multimodal Efficient Layer Trimming without Labels</a></td><td>45</td><td>3</td><td>Multimodal</td><td>라벨 없이 multimodal 모델 layer를 제거해 효율화하는 방법으로 on-device 추론에 도움되나 일반적 압축 기법임</td></tr>
<tr><td>212</td><td><a href='https://arxiv.org/abs/2612.01206'>Video-PiD: One-Step High Resolution Streaming Pixel Diffusion Renderer for Video World Models</a></td><td>45</td><td>3</td><td>World Model</td><td>video world model용 one-step pixel diffusion 렌더러로 지연 개선 위주의 engineering임</td></tr>
<tr><td>213</td><td><a href='https://arxiv.org/abs/2612.01656'>Tracking over a Thousand Objects with Frozen SAM</a></td><td>45</td><td>3</td><td>Video</td><td>frozen SAM 추적을 객체별 window로 1000개 이상 확장해 14배 빠르게 하는 효율화이며 응용이 다양함</td></tr>
<tr><td>214</td><td><a href='https://arxiv.org/abs/2612.01964'>MySAM: Inverting Any Object Identity into the Prompt Space of SAM3</a></td><td>45</td><td>3</td><td>CV</td><td>SAM3 prompt 공간에 물체 identity를 inversion해 개인화 분할함. 참신하나 로봇 연결은 간접적임</td></tr>
<tr><td>215</td><td><a href='https://arxiv.org/abs/2612.00078'>AdaOPD: Multi-Turn Adaptive On-Policy Distillation of LLM Agents with Prefix Replay</a></td><td>45</td><td>3</td><td>RL</td><td>LLM agent의 multi-turn on-policy distillation에 prefix replay를 도입함. 환경 상호작용 비용을 줄이는 아이디어이나 LLM 중심임</td></tr>
<tr><td>216</td><td><a href='https://arxiv.org/abs/2612.00794'>ProxyCam: Extreme-View Video Reshooting with Proxy Representation</a></td><td>45</td><td>2</td><td>Video</td><td>단순 3D primitive proxy로 극단적 시점 변화 video reshooting을 제어하나 생성 응용 중심임</td></tr>
<tr><td>217</td><td><a href='https://arxiv.org/abs/2612.00844'>StandIn: Restoring Position and Attention Mass in Training-Free Visual Token Pruning</a></td><td>45</td><td>2</td><td>Multimodal</td><td>visual token pruning 후 position과 attention mass를 복원하는 training-free 효율화로 분석은 깔끔하나 incremental임</td></tr>
<tr><td>218</td><td><a href='https://arxiv.org/abs/2612.01172'>One Change at a Time: Compositional Text-to-Image Generation via Counterfactual Interventions</a></td><td>45</td><td>2</td><td>Generative</td><td>3D 시뮬레이션으로 단일 요인 반사실 쌍을 만들어 T2I 조합 생성을 개선하나 로보틱스와는 거리가 멈</td></tr>
<tr><td>219</td><td><a href='https://arxiv.org/abs/2612.02417'>Reason2Relight: Relighting Gaussian Scenes with VLM Priors</a></td><td>45</td><td>2</td><td>3D Vision</td><td>VLM prior로 3D Gaussian 장면을 relight함. 그래픽스 응용임</td></tr>
<tr><td>220</td><td><a href='https://arxiv.org/abs/2612.02425'>Characterizing Latent Reasoning Dynamics in LLMs</a></td><td>45</td><td>2</td><td>NLP</td><td>KV-cache VAE로 LLM 추론 궤적을 상태공간 dynamics로 분석함. inference-time scaling 개선도 보이나 LLM 한정임</td></tr>
<tr><td>221</td><td><a href='https://arxiv.org/abs/2612.01681'>Self-Context: Graph-Based Context Self-Management for Long-Horizon Agents</a></td><td>45</td><td>1</td><td>NLP</td><td>long-horizon agent 그래프 context 자기 관리, 로봇 연결 약함</td></tr>
<tr><td>222</td><td><a href='https://arxiv.org/abs/2612.01797'>SAVE-CoT: Stepwise Actionable Verification for Evidence-Grounded Chain-of-Thought</a></td><td>45</td><td>1</td><td>Multimodal</td><td>단계별 검증 visually grounded CoT, 로봇 연결 약함</td></tr>
<tr><td>223</td><td><a href='https://arxiv.org/abs/2612.01955'>When to End, Which to Invoke Next: Transition-Aware Tokenized Procedural Memory for LLMs</a></td><td>45</td><td>1</td><td>NLP</td><td>전이 인지 토큰화 procedural memory, skill 재사용과 개념적 유사성 있음</td></tr>
<tr><td>224</td><td><a href='https://arxiv.org/abs/2612.02061'>Generative Curation Yields Bigger and Better Data for Pretraining LLMs</a></td><td>45</td><td>0</td><td>NLP</td><td>생성적 큐레이션으로 LLM 사전학습 데이터 개선, 로봇과 무관함</td></tr>
<tr><td>225</td><td><a href='https://arxiv.org/abs/2612.00364'>Separating Base-Model and RL Contributions to Math Reasoning Gains</a></td><td>45</td><td>0</td><td>RL</td><td>math RL 이득에서 base 모델과 RL 기여 분리, 로봇과 무관하나 분석 방법은 일반적임</td></tr>
<tr><td>226</td><td><a href='https://arxiv.org/abs/2612.00577'>Zero-Data On-Policy Self-Evolution of Large Language Models</a></td><td>45</td><td>0</td><td>RL</td><td>zero-data on-policy self-evolution, 로봇과 무관함</td></tr>
<tr><td>227</td><td><a href='https://arxiv.org/abs/2612.02014'>Beyond Reweighting: Architectural Post-Training for Reasoning LLMs</a></td><td>45</td><td>0</td><td>NLP</td><td>reasoning LLM architectural post-training, 로봇과 무관함</td></tr>
<tr><td>228</td><td><a href='https://arxiv.org/abs/2612.01731'>Where and How Far: Geometry-Aware Completion for Amodal Segmentation</a></td><td>44</td><td>4</td><td>CV</td><td>GEODE가 가려진 윤곽 기하를 명시해 amodal 분할함. zero-shot 이득이 크나 분할 모듈 개선 수준임</td></tr>
<tr><td>229</td><td><a href='https://arxiv.org/abs/2612.01965'>Boxes or Features? Heterogeneous Collaborative Perception with a Partner That Trains Only on Its Own Data</a></td><td>44</td><td>3</td><td>3D Vision</td><td>이종 협력 인식에서 late fusion이 feature 융합보다 강함을 실증하고 원인을 분석함. 자율주행 V2X 한정임</td></tr>
<tr><td>230</td><td><a href='https://arxiv.org/abs/2612.01843'>Fire-Bust3r: Learning to Reconstruct and Resimulate Fire from a Single Video</a></td><td>44</td><td>2</td><td>3D Vision</td><td>단일 영상에서 편집 가능한 3D 불꽃을 복원하고 재시뮬레이션함. 그래픽스 성격이 강함</td></tr>
<tr><td>231</td><td><a href='https://arxiv.org/abs/2612.02025'>SIMB: Self-Improving Cross-Modal Distillation via a Mixture-of-Bridges without Forgetting</a></td><td>44</td><td>2</td><td>Multimodal</td><td>Omni MLLM 확장 시 forgetting 없는 cross-modal distillation임. 로봇과 거리 있음</td></tr>
<tr><td>232</td><td><a href='https://arxiv.org/abs/2612.00077'>PureLoRA+: Rethinking Joint Training for Multimodal Continual Instruction Tuning</a></td><td>44</td><td>2</td><td>Multimodal</td><td>joint training보다 독립 expert와 soft routing이 낫다는 점을 보이고 PureLoRA+를 제안함. 34개 task benchmark 기준이며 로봇 연결 약함</td></tr>
<tr><td>233</td><td><a href='https://arxiv.org/abs/2612.01985'>Guiding Unified Multimodal Models to Generate Images from Long Prompts</a></td><td>43</td><td>1</td><td>Generative</td><td>통합 멀티모달 모델의 긴 prompt 이미지 생성 유도임. 로봇 무관함</td></tr>
<tr><td>234</td><td><a href='https://arxiv.org/abs/2612.01333'>Application-Oriented Evaluation of Embodied Manipulation: A Capability-Centered Review and Design Guide</a></td><td>42</td><td>7</td><td>Embodied AI</td><td>manipulation benchmark 18개를 능력 중심으로 리뷰하고 평가 SOP를 제안함. 집계 가중치로 순위가 뒤집힌다는 분석은 유용함</td></tr>
<tr><td>235</td><td><a href='https://arxiv.org/abs/2612.01853'>Metrically Biased, Visually Consistent: The Error Structure of Depth-Lifted Dynamic Points in Monocular-Inertial SLAM</a></td><td>42</td><td>6</td><td>SLAM</td><td>단안-관성 SLAM에서 depth로 올린 동적 점의 오차 구조를 분석함. 이론 분석이 있으나 범위가 좁음</td></tr>
<tr><td>236</td><td><a href='https://arxiv.org/abs/2612.01920'>HALo: Hilbert-Space Active Localizability for Scalar Field Navigation</a></td><td>42</td><td>6</td><td>Navigation</td><td>scalar field에서 Hilbert 공간 localizability로 능동 항법함. active perception 성격이 있으나 센서 제약 설정이 좁음</td></tr>
<tr><td>237</td><td><a href='https://arxiv.org/abs/2612.01074'>A Vision Model for Localisation and Motion Prediction in Autonomous Guidewire Navigation</a></td><td>42</td><td>5</td><td>Manipulation</td><td>유도철선 자율 항법용 위치추정과 움직임 예측 pipeline으로 시뮬레이션 중심이고 규모가 작음</td></tr>
<tr><td>238</td><td><a href='https://arxiv.org/abs/2612.00853'>GROW: A Diagnostic Egocentric VideoQA Benchmark for Orchard Decision Reasoning</a></td><td>42</td><td>4</td><td>Video</td><td>과수원 작업 egocentric VideoQA benchmark로 embodied 응용 맥락은 있으나 benchmark 기여뿐임</td></tr>
<tr><td>239</td><td><a href='https://arxiv.org/abs/2612.00927'>Detect Then Refine: Image-Derived Geometry for LiDAR Map Updating</a></td><td>42</td><td>4</td><td>3D Vision</td><td>카메라 영상 기반 LiDAR 지도 갱신을 detect-then-refine으로 평가한 분석으로 지도 유지 관점에서 관련 있으나 새 방법은 제한적임</td></tr>
<tr><td>240</td><td><a href='https://arxiv.org/abs/2612.01640'>AgroMap3D: Reliability-Aware Dense Mapping from Agricultural UAV Video</a></td><td>42</td><td>4</td><td>3D Vision</td><td>농업 UAV 영상에서 신뢰도 가중 pose graph로 밀집 지도를 만드는 응용 시스템임</td></tr>
<tr><td>241</td><td><a href='https://arxiv.org/abs/2612.02074'>Talk to look: Modulating spiking-based visual attention through keyword spotting on FPGA</a></td><td>42</td><td>4</td><td>Embodied AI</td><td>음성 키워드로 spiking 시각 주의를 조절하는 FPGA 시스템임. 로봇용 language-guided attention을 지향하나 소규모 시연임</td></tr>
<tr><td>242</td><td><a href='https://arxiv.org/abs/2612.00182'>PumpKin: Shared-Dynamics Imagination Approach to Long-tailed Video Scene Graph Generation</a></td><td>42</td><td>3</td><td>Video</td><td>long-tail video scene graph 생성을 위한 상상 기반 보강으로 scene graph 주제이나 incremental임</td></tr>
<tr><td>243</td><td><a href='https://arxiv.org/abs/2612.00223'>Revisiting Rotary Frequencies for Multi-View Attention</a></td><td>42</td><td>3</td><td>3D Vision</td><td>multi-view attention의 RoPE 주파수 선택 분석으로 간단하고 유용하나 이득이 데이터셋별로 다름</td></tr>
<tr><td>244</td><td><a href='https://arxiv.org/abs/2612.00442'>Reinforcing Abstention in 3D-LLMs: Why the Starting Checkpoint Matters</a></td><td>42</td><td>3</td><td>Multimodal</td><td>3D-LLM에서 GRPO로 답변 보류를 학습할 때 시작 checkpoint 영향을 분석하며 실증 분석은 유용하나 범위가 좁음</td></tr>
<tr><td>245</td><td><a href='https://arxiv.org/abs/2612.00520'>LoRATv3: Foveated Search and Low-Cost Relocation in Frame-Wise Causal Trackers</a></td><td>42</td><td>3</td><td>CV</td><td>visual tracker의 foveated 탐색과 재탐색으로 성능이 오르나 incremental임</td></tr>
<tr><td>246</td><td><a href='https://arxiv.org/abs/2612.00713'>VLMat: VLM-Guided Multi-View Material Estimation for Complex Scenes</a></td><td>42</td><td>3</td><td>3D Vision</td><td>VLM 사전지식과 다시점 correspondence로 재질을 추정하는 feed-forward 방법으로 조작용 재질 인식에 간접 연결됨</td></tr>
<tr><td>247</td><td><a href='https://arxiv.org/abs/2612.00937'>Field-PIC: Point Cloud In-Context Learning via Field Transfer</a></td><td>42</td><td>3</td><td>3D Vision</td><td>point cloud in-context learning에서 field transfer로 새 연산을 따르게 하는 아이디어이나 ShapeNet 수준 실험임</td></tr>
<tr><td>248</td><td><a href='https://arxiv.org/abs/2612.01596'>Pace Motion Your Way: Decoupling Content and Timing in Motion Tokenization</a></td><td>42</td><td>3</td><td>Generative</td><td>motion 내용과 속도를 분리한 tokenizer로 흥미로우나 인체 text-to-motion 한정임</td></tr>
<tr><td>249</td><td><a href='https://arxiv.org/abs/2612.02457'>MARS: Segment Anything via Correspondence Matching</a></td><td>42</td><td>3</td><td>CV</td><td>correspondence matching으로 SAM을 재정의함. 참신하나 개선 폭은 모듈 수준임</td></tr>
<tr><td>250</td><td><a href='https://arxiv.org/abs/2612.00514'>LFM3 Technical Report</a></td><td>42</td><td>3</td><td>Multimodal</td><td>휴대폰과 로봇 등 edge용 multimodal 모델 기술 보고서임. 학술적 새로움은 제한적임</td></tr>
<tr><td>251</td><td><a href='https://arxiv.org/abs/2612.00829'>CLUE: Correlated Latent Uncertainty for Single-Pass Deep Uncertainty Estimation</a></td><td>42</td><td>3</td><td>LG</td><td>single-pass 불확실성 추정 프레임워크임. 안전 제어에 쓸 수 있으나 로봇 검증은 없음</td></tr>
<tr><td>252</td><td><a href='https://arxiv.org/abs/2612.01025'>Exact Fits, Unstable Loops: Finite-Step Distribution Matching with Rebuilt Targets</a></td><td>42</td><td>3</td><td>RL</td><td>policy 갱신의 distribution matching 재구성 target 불안정성을 이론 분석함. 정책 최적화 일반 이론임</td></tr>
<tr><td>253</td><td><a href='https://arxiv.org/abs/2612.01280'>Accelerating Dynamical Systems Simulation via Modified-Equation-Aware Learning</a></td><td>42</td><td>3</td><td>LG</td><td>modified equation을 반영해 동역학 simulation을 가속함. 학습형 동역학 모델에 유용하나 로봇 직접 연결은 약함</td></tr>
<tr><td>254</td><td><a href='https://arxiv.org/abs/2612.02229'>Lattice: From Tabular Foundation Models to General-Purpose Predictive Systems</a></td><td>42</td><td>3</td><td>LG</td><td>tabular foundation model Lattice와 Predictive Harness임. 로봇 manipulation 응용이 일부 있으나 세부는 불명확함</td></tr>
<tr><td>255</td><td><a href='https://arxiv.org/abs/2612.00475'>AtlasEdit: From Adaptation Knowledge to Sparse Weight Updates</a></td><td>42</td><td>2</td><td>LG</td><td>LLM이 계획한 sparse weight patch로 도메인 적응하는 구조로 아이디어는 있으나 분류 과제에 한정됨</td></tr>
<tr><td>256</td><td><a href='https://arxiv.org/abs/2612.00724'>RAVO: Reliability-Aware Visual On-Policy Distillation</a></td><td>42</td><td>2</td><td>Multimodal</td><td>시각 on-policy distillation에 신뢰도 gating을 넣는 방법으로 일반적 RL 기법 개선임</td></tr>
<tr><td>257</td><td><a href='https://arxiv.org/abs/2612.00817'>Equal Importance, Not Equal Area: Quantile Tokenization for Vision Backbones</a></td><td>42</td><td>2</td><td>CV</td><td>중요도 기반 quantile tokenization으로 ViT 효율을 올리나 분류 점수 개선 수준임</td></tr>
<tr><td>258</td><td><a href='https://arxiv.org/abs/2612.01097'>When Is Information Seeking Enough? An Agreement-Based Stopping Rule for Text-Only Agentic LLMs on Visual Questions</a></td><td>42</td><td>2</td><td>Multimodal</td><td>두 샘플 일치로 정보 탐색 중단을 결정하는 training-free 규칙으로 active 질의 관점은 있으나 VQA 한정임</td></tr>
<tr><td>259</td><td><a href='https://arxiv.org/abs/2612.01154'>Adaptive Token Selection via Dynamic Routing Tree for Video Large Language Models</a></td><td>42</td><td>2</td><td>Video</td><td>Video LLM token 압축의 training-free 적응 선택으로 효율화 기법임</td></tr>
<tr><td>260</td><td><a href='https://arxiv.org/abs/2612.01299'>4K4World: Photorealistic Feed-Forward 3D Gaussian Splatting at 4K Resolution</a></td><td>42</td><td>2</td><td>3D Vision</td><td>4K feed-forward 3DGS를 frustum voxel로 효율화하는 engineering 성격임</td></tr>
<tr><td>261</td><td><a href='https://arxiv.org/abs/2612.02022'>GeoSCORE: Geometry-Aware Scoring for Structured Visual Prediction in Large Multimodal Models</a></td><td>42</td><td>2</td><td>Multimodal</td><td>LMM의 구조화 시각 예측에 geometry-aware 점수를 도입함. loss 설계 개선 수준임</td></tr>
<tr><td>262</td><td><a href='https://arxiv.org/abs/2612.02350'>Image Robustness Does Not Imply Video Robustness: The Limits of Single-Frame Evaluation</a></td><td>42</td><td>2</td><td>Video</td><td>이미지 robustness가 비디오 robustness를 예측하지 못함을 보임. 평가 분석 연구임</td></tr>
<tr><td>263</td><td><a href='https://arxiv.org/abs/2612.02428'>Video Models as Generative Renderers: Foundations, Interfaces, Systems, and Beyond</a></td><td>42</td><td>2</td><td>Video</td><td>비디오 모델을 generative renderer로 보는 survey성 글임. 새 방법 기여는 약함</td></tr>
<tr><td>264</td><td><a href='https://arxiv.org/abs/2612.02142'>Late Activation: A Better Reward-Diversity Trade-off for RL-Tuned Flow Models</a></td><td>42</td><td>2</td><td>Generative</td><td>RL 튜닝된 flow model의 diversity 손실을 노이즈 구간별로 진단하고 late activation으로 완화함. 간단하고 재학습 불필요하나 이미지 생성 한정임</td></tr>
<tr><td>265</td><td><a href='https://arxiv.org/abs/2612.02376'>Self-Evolve Safely: Quantifying and Mitigating Misevolution in Multimodal Agents with Uncertainty and Intent</a></td><td>42</td><td>2</td><td>Multimodal</td><td>멀티모달 self-evolving agent의 misevolution 완화, 로봇 연결 약함</td></tr>
<tr><td>266</td><td><a href='https://arxiv.org/abs/2612.00114'>LiveSeed: Attention Entropy Knows Which Seeds to Keep</a></td><td>42</td><td>1</td><td>Generative</td><td>attention entropy로 diffusion seed를 조기 선별하는 test-time 효율화 아이디어는 깔끔하나 text-to-image에 한정됨</td></tr>
<tr><td>267</td><td><a href='https://arxiv.org/abs/2612.01055'>Picture Book for Visual Representation Models</a></td><td>42</td><td>1</td><td>CV</td><td>표현 안정성으로 대표 exemplar를 뽑는 분석적 아이디어이나 응용 범위가 좁음</td></tr>
<tr><td>268</td><td><a href='https://arxiv.org/abs/2612.01437'>Anchored and Aging: A Deep Dive into What Attention Sinks Do in Next-Scale Visual Autoregression</a></td><td>42</td><td>1</td><td>Generative</td><td>next-scale 자기회귀 모델의 attention sink 분석으로 이해에는 도움되나 로보틱스와 거리가 멈</td></tr>
<tr><td>269</td><td><a href='https://arxiv.org/abs/2612.01625'>Learning to Reason More Implicitly Improves Explicit Reasoning on Harder Problems</a></td><td>42</td><td>1</td><td>NLP</td><td>step dropout으로 암묵적 추론을 학습시켜 더 어려운 문제에 일반화함. 아이디어는 단순하나 분석이 있음</td></tr>
<tr><td>270</td><td><a href='https://arxiv.org/abs/2612.00940'>Speculate Wide, Answer Narrow: Lossless Speculative Tool Execution for Reasoning Agents</a></td><td>42</td><td>1</td><td>NLP</td><td>추론 agent의 speculative tool 실행 가속, 로봇과 직접 연관 약함</td></tr>
<tr><td>271</td><td><a href='https://arxiv.org/abs/2612.01725'>Emotion-Disentangled Memory Management Framework for LLM Agents</a></td><td>42</td><td>1</td><td>NLP</td><td>감정 분리 LLM agent 메모리 관리, 대화 도메인이라 로봇 연결 약함</td></tr>
<tr><td>272</td><td><a href='https://arxiv.org/abs/2612.00870'>HybridSpec-CUA: Accelerating Long-Horizon Computer-Use Agents with Hybrid Interfaces via Irreversibility-Aware Speculation</a></td><td>42</td><td>1</td><td>NLP</td><td>computer-use agent speculation 가속, 로봇과 무관함</td></tr>
<tr><td>273</td><td><a href='https://arxiv.org/abs/2612.01473'>Help Is Not Always a Cost: Difficulty-Aware RL for Efficient Hybrid Intelligence</a></td><td>42</td><td>1</td><td>RL</td><td>난이도 인지 hybrid 로컬-클라우드 RL, 로봇과 무관함</td></tr>
<tr><td>274</td><td><a href='https://arxiv.org/abs/2612.01798'>GenViC: Learning to Generate, Verify, and Commit for Agentic Long Audio-Video Generation</a></td><td>42</td><td>1</td><td>Video</td><td>긴 audio-video 생성 generate-verify-commit, 로봇 연결 약함</td></tr>
<tr><td>275</td><td><a href='https://arxiv.org/abs/2612.00380'>Do LLMs Know What They Have Seen?</a></td><td>42</td><td>0</td><td>NLP</td><td>LLM 친숙도 판단과 실제 지식 간 괴리를 통제 실험으로 보인 분석 연구, 로봇과 무관함</td></tr>
<tr><td>276</td><td><a href='https://arxiv.org/abs/2612.00773'>PheromoneLM: Causal Ridge Memory and Higher-Order Binding for Fixed-State Language Modeling</a></td><td>42</td><td>0</td><td>LG</td><td>고정 상태 언어 모델 연상 memory, 로봇과 무관함</td></tr>
<tr><td>277</td><td><a href='https://arxiv.org/abs/2612.01698'>CP-MOPD: Consensus Policy-Guided Multimodal Multi-Expert On-Policy Distillation</a></td><td>42</td><td>0</td><td>Multimodal</td><td>합의 정책 기반 멀티 expert on-policy distillation, 로봇과 무관함</td></tr>
<tr><td>278</td><td><a href='https://arxiv.org/abs/2612.02167'>Duet-PRM: Factorizing Plan Reliability and Step Correctness in Process Reward Models</a></td><td>42</td><td>0</td><td>NLP</td><td>PRM에서 plan 신뢰와 step 정확도 분해, 로봇과 무관함</td></tr>
<tr><td>279</td><td><a href='https://arxiv.org/abs/2612.00636'>Physical AI through Touch: From Embodied Perception and Learning to Foundation and World Models for Robotic Manipulation</a></td><td>40</td><td>8</td><td>Manipulation</td><td>촉각 중심 Physical AI survey임. taxonomy와 평가 프로토콜 제안이나 새 실험은 없음</td></tr>
<tr><td>280</td><td><a href='https://arxiv.org/abs/2612.00358'>StealthDrift: Stealthy Physical Mislocation Attack against Vision-based Autonomous Driving Systems</a></td><td>40</td><td>3</td><td>CV</td><td>자율주행 perception 대상 은밀한 위치 drift 공격과 방어로 closed-loop 실험은 있으나 로봇 학습과 거리가 있음</td></tr>
<tr><td>281</td><td><a href='https://arxiv.org/abs/2612.02438'>SniffQA: Smelling and Reasoning about Hidden Sources in Odor Mixtures</a></td><td>40</td><td>3</td><td>Multimodal</td><td>냄새 혼합물의 숨은 원인을 추론하는 benchmark임. 새 감각 모달리티이나 로봇 적용은 약함</td></tr>
<tr><td>282</td><td><a href='https://arxiv.org/abs/2612.00510'>Self-Improving AI Agents on Heterogeneous Edge-Cloud Hardware: Fundamentals, Framework, and Case Study</a></td><td>40</td><td>3</td><td>LG</td><td>edge-cloud 이종 하드웨어에서 self-improving agent를 다룸. 개념 정리 수준임</td></tr>
<tr><td>283</td><td><a href='https://arxiv.org/abs/2612.00393'>TriAct: Video Object Insertion with Action, Reaction, and Interaction</a></td><td>40</td><td>2</td><td>Video</td><td>상호작용 영상 객체 삽입 생성 과제로 로보틱스와 거리가 멈</td></tr>
<tr><td>284</td><td><a href='https://arxiv.org/abs/2612.00762'>TweenGS: Supervising 4D Gaussians Between Captured Frames</a></td><td>40</td><td>2</td><td>3D Vision</td><td>4DGS의 프레임 사이 supervision을 보간으로 보강하는 방법으로 incremental임</td></tr>
<tr><td>285</td><td><a href='https://arxiv.org/abs/2612.01112'>VisionCreator-S1: Evolving Visual-Generation Agents via Skill-GRPO Optimization</a></td><td>40</td><td>2</td><td>RL</td><td>텍스트 skill을 학습 변수로 다루는 Skill-GRPO로 흥미로우나 시각 생성 agent에 한정됨</td></tr>
<tr><td>286</td><td><a href='https://arxiv.org/abs/2612.01566'>Make Diffusion Models Quasi-Autoregressive for 3D Reconstruction</a></td><td>40</td><td>2</td><td>3D Vision</td><td>multi-view diffusion을 quasi-autoregressive로 fine-tuning하는 일반 기법으로 incremental임</td></tr>
<tr><td>287</td><td><a href='https://arxiv.org/abs/2612.01641'>Rendering Measures Curvedness: An Exact Spherical-Averaging Identity for Multi-View Normal-Map Structure Tensors</a></td><td>40</td><td>2</td><td>3D Vision</td><td>다시점 normal map 집계가 곡률을 잰다는 정확한 항등식 증명으로 이론은 깔끔하나 영향 범위가 좁음</td></tr>
<tr><td>288</td><td><a href='https://arxiv.org/abs/2612.01720'>PéPITE: Position-Preserving Image Token Exclusion for Efficient GUI Grounding</a></td><td>40</td><td>2</td><td>Multimodal</td><td>GUI grounding용 image token 제거로 효율 개선함. 기여가 incremental하고 로봇과 거리 있음</td></tr>
<tr><td>289</td><td><a href='https://arxiv.org/abs/2612.01895'>SceneOne: Asymmetric Answers to a Symmetric Question in Open VLMs</a></td><td>40</td><td>2</td><td>Multimodal</td><td>동일 이미지 비교 질문에 VLM이 비대칭으로 답하는 현상을 분석함. 진단적 가치가 있으나 해결 기여는 작음</td></tr>
<tr><td>290</td><td><a href='https://arxiv.org/abs/2612.00091'>Gradient-Aware Scheduling: Coupling Curriculum and Staleness for Async Reinforcement Learning</a></td><td>40</td><td>2</td><td>RL</td><td>비동기 RL의 staleness 스케줄링 주장을 348회 실험으로 재검증하고 stale sample 제거가 역효과임을 보임. 엄밀한 분석이나 LLM 중심임</td></tr>
<tr><td>291</td><td><a href='https://arxiv.org/abs/2612.01277'>The Price of Imperfect Process Rewards: Bias Floors and Finite-Budget Reversals</a></td><td>40</td><td>2</td><td>RL</td><td>불완전한 process reward의 bias floor 이론 분석임. 이론 기여이나 로봇 거리 있음</td></tr>
<tr><td>292</td><td><a href='https://arxiv.org/abs/2612.00307'>Who Drew That Pixel? Fine-Grained Visual Attribution for Image-to-Code Generation and Editing</a></td><td>40</td><td>1</td><td>Multimodal</td><td>image-to-code RL의 요소 단위 credit assignment로 아이디어는 좋으나 로보틱스와 무관함</td></tr>
<tr><td>293</td><td><a href='https://arxiv.org/abs/2612.02042'>CruxSearch: Benchmarking Reasoning-Intensive Multimodal Agentic Search</a></td><td>40</td><td>1</td><td>Multimodal</td><td>추론 중심 멀티모달 검색 agent benchmark임. 로봇 무관함</td></tr>
<tr><td>294</td><td><a href='https://arxiv.org/abs/2612.02269'>Minimum-Sufficient Decoding for Hallucination Mitigation in Audio-Visual LLMs</a></td><td>40</td><td>1</td><td>Multimodal</td><td>audio-visual LLM의 hallucination을 최소 충분 decoding으로 완화함. 로봇 무관함</td></tr>
<tr><td>295</td><td><a href='https://arxiv.org/abs/2612.02434'>Code-based Image Generation: Benchmarking, Baselines, and Improved Rewards</a></td><td>40</td><td>1</td><td>Generative</td><td>코드 기반 이미지 생성 benchmark와 reward임. 로봇 무관함</td></tr>
<tr><td>296</td><td><a href='https://arxiv.org/abs/2612.00071'>SDVD Fine-Tuning with One Trainable Scale per Singular Value</a></td><td>40</td><td>1</td><td>LG</td><td>특이값마다 학습 scale 하나인 PEFT 어댑터임. 작은 모듈 개선임</td></tr>
<tr><td>297</td><td><a href='https://arxiv.org/abs/2612.01075'>DIAL: Diffusion Post-Training for Inference-Time Adjustable Alignment by Reward Importance and Strength</a></td><td>40</td><td>1</td><td>Generative</td><td>추론 시 조절 가능한 diffusion reward 정렬임. 로봇 무관함</td></tr>
<tr><td>298</td><td><a href='https://arxiv.org/abs/2612.00020'>Relational State Memory: Remembering What Relationships Become</a></td><td>40</td><td>1</td><td>NLP</td><td>관계 상태 memory, 로봇 연결 약함</td></tr>
<tr><td>299</td><td><a href='https://arxiv.org/abs/2612.00496'>TrimData: Transfer-Aware Multimodal Data Selection</a></td><td>40</td><td>1</td><td>Multimodal</td><td>VLM용 transfer-aware 데이터 선택, 데이터 선택 위주임</td></tr>
<tr><td>300</td><td><a href='https://arxiv.org/abs/2612.01105'>CAR-KV: Conditional Visual KV Incremental Delivery for Disaggregated Edge VLM Serving</a></td><td>40</td><td>1</td><td>Multimodal</td><td>VLM edge serving KV 증분 전송, 효율 시스템 연구임</td></tr>
<tr><td>301</td><td><a href='https://arxiv.org/abs/2612.01531'>Latent Semantic Stress in Behaviorally Correct Vision-Language Decisions</a></td><td>40</td><td>1</td><td>Multimodal</td><td>VLM 결정의 잠재 의미 stress 분석, 로봇과 무관함</td></tr>
<tr><td>302</td><td><a href='https://arxiv.org/abs/2612.02298'>WebRelay: Plan-First Synthesis of Verifiable Long-Horizon Tasks for Browser Agents</a></td><td>40</td><td>1</td><td>NLP</td><td>브라우저 agent 장기 과제 합성, 로봇과 무관함</td></tr>
<tr><td>303</td><td><a href='https://arxiv.org/abs/2612.02456'>Knowing Where Is Not Enough: Evaluating Multimodal Evidence Acquisition in Search Agents</a></td><td>40</td><td>1</td><td>Multimodal</td><td>search agent 멀티모달 증거 획득 평가, 로봇과 무관함</td></tr>
<tr><td>304</td><td><a href='https://arxiv.org/abs/2612.00779'>Dynamic Processing During Generation: Quality Checking and Rewind in the LLM Inference Server</a></td><td>40</td><td>0</td><td>NLP</td><td>추론 서버에서 문단 품질 검사 후 rewind하는 구조, 로봇과 무관함</td></tr>
<tr><td>305</td><td><a href='https://arxiv.org/abs/2612.02436'>When Budget Forcing Fails: Forced &quot;Wait&quot; Extensions Add Little Beyond the Token Cap and Run-to-Run Noise</a></td><td>40</td><td>0</td><td>NLP</td><td>budget forcing의 wait 효과 재검증, 로봇과 무관함</td></tr>
<tr><td>306</td><td><a href='https://arxiv.org/abs/2612.00733'>MESH: Co-Evolving Beliefs and Solutions for Recursively Self-Improving Discovery</a></td><td>40</td><td>0</td><td>AI</td><td>belief와 solution 공진화 발견 agent, 로봇과 무관함</td></tr>
<tr><td>307</td><td><a href='https://arxiv.org/abs/2612.01081'>Student Decisions Also Matter in On-Policy Distillation</a></td><td>40</td><td>0</td><td>RL</td><td>on-policy distillation의 student 결정 문제, 로봇과 무관함</td></tr>
<tr><td>308</td><td><a href='https://arxiv.org/abs/2612.01614'>Bayesian Graphical Memory for Active Evidence Retrieval in Large Language Models</a></td><td>40</td><td>0</td><td>NLP</td><td>Bayesian graphical memory 능동 증거 검색, 로봇과 무관함</td></tr>
<tr><td>309</td><td><a href='https://arxiv.org/abs/2612.00432'>Tactile-Based Robotic Object Manipulation: From Contact Perception and Sensorimotor Learning to Embodied Tactile Intelligence</a></td><td>38</td><td>8</td><td>Manipulation</td><td>촉각 기반 manipulation survey임. 정리는 포괄적이나 새 방법이나 실험은 없음</td></tr>
<tr><td>310</td><td><a href='https://arxiv.org/abs/2612.00389'>iCub-LeRobot: A VR Teleoperation Framework for Scalable VLA Dataset Generation</a></td><td>38</td><td>7</td><td>VLA</td><td>iCub용 VR 텔레오퍼레이션과 LeRobot 데이터 변환 프레임워크임. MuJoCo 단일 팔 검증뿐인 도구 성격임</td></tr>
<tr><td>311</td><td><a href='https://arxiv.org/abs/2612.01506'>Invariant EKF Based Active SLAM for 3D Exploration with Frontier-Guided Uncertainty-Aware Action Selection</a></td><td>38</td><td>6</td><td>SLAM</td><td>invariant EKF 기반 active SLAM으로 frontier 탐색함. 고전 방법의 점진 개선이고 MATLAB 위주 실험임</td></tr>
<tr><td>312</td><td><a href='https://arxiv.org/abs/2612.01556'>Touch Before You Harvest: A Simulator for Tactile Ripeness Grading in Robotic Tomato Harvesting</a></td><td>38</td><td>6</td><td>Tactile</td><td>토마토 숙도 판정용 촉각 수확 시뮬레이터임. 시뮬레이션 결과만이고 실기 검증이 없음</td></tr>
<tr><td>313</td><td><a href='https://arxiv.org/abs/2612.00006'>Lebesgue Integral-based Shape Vector Descriptors with Applications to GPS-Denied UAV Localization</a></td><td>38</td><td>3</td><td>Navigation</td><td>UAV GPS-denied 위치추정용 descriptor의 수학적 연속성 증명 중심이며 실험은 소규모 항공영상 1곳뿐임</td></tr>
<tr><td>314</td><td><a href='https://arxiv.org/abs/2612.00573'>Beyond Risky Activities: Bridging the Supervision Gap for Situational Risk Reasoning</a></td><td>38</td><td>3</td><td>Multimodal</td><td>활동-장면 상호작용 위험 추론용 VLM 데이터셋으로 safety 관련은 있으나 dataset fine-tuning 위주임</td></tr>
<tr><td>315</td><td><a href='https://arxiv.org/abs/2612.00784'>What Matters for Event-Based Asynchronous Neural Networks? A Unified Benchmark and An Empirical Study</a></td><td>38</td><td>3</td><td>CV</td><td>event camera 비동기 네트워크 설계 요소를 분리해 분석한 benchmark 성격이 강함</td></tr>
<tr><td>316</td><td><a href='https://arxiv.org/abs/2612.01529'>Efficient Post-hoc Calibration in Object Detection without Held-Out Data</a></td><td>38</td><td>3</td><td>CV</td><td>별도 held-out 없이 detector confidence를 보정하는 방법으로 안전 관련 신뢰도 이슈는 있으나 incremental임</td></tr>
<tr><td>317</td><td><a href='https://arxiv.org/abs/2612.02375'>$\mathbf{D^4}$: Dense Depth from Differential Defocus</a></td><td>38</td><td>3</td><td>3D Vision</td><td>differential defocus 기반 dense depth임. 광학 특화 기법임</td></tr>
<tr><td>318</td><td><a href='https://arxiv.org/abs/2612.00147'>TENON: Structured Co-Latents for Compositional 3D Generation</a></td><td>38</td><td>2</td><td>3D Vision</td><td>part 구조를 가진 3D 생성으로 조작용 asset에는 유용할 수 있으나 직접 연결은 약함</td></tr>
<tr><td>319</td><td><a href='https://arxiv.org/abs/2612.00333'>Rethinking Compact (&lt;1M) Vision Models: Balancing Accuracy and Speed through Multi-Path Atrous Convolutions</a></td><td>38</td><td>2</td><td>CV</td><td>sub-1M 파라미터 compact 모델 설계로 edge 효율은 있으나 incremental architecture임</td></tr>
<tr><td>320</td><td><a href='https://arxiv.org/abs/2612.00631'>CSTLoc: Adapting Vision Foundation Models for Cross-SpatioTemporal Instance Localization</a></td><td>38</td><td>2</td><td>CV</td><td>가시광-적외 인스턴스 위치추정에 LoRA adapter를 붙이는 dataset 특화 기여임</td></tr>
<tr><td>321</td><td><a href='https://arxiv.org/abs/2612.01353'>NOVATE: Closed-Loop Rate--Distortion Optimization for Training-Free Video Token Compression</a></td><td>38</td><td>2</td><td>Video</td><td>Video LLM token 압축을 rate-distortion으로 풀어 효율화하는 training-free 기법임</td></tr>
<tr><td>322</td><td><a href='https://arxiv.org/abs/2612.01363'>When Does Agentic Video Understanding Help Livestream Product QA?</a></td><td>38</td><td>2</td><td>Video</td><td>라이브커머스 QA에서 agentic 탐색의 이득을 분석하며 능동 탐색 관점은 있으나 도메인이 한정적임</td></tr>
<tr><td>323</td><td><a href='https://arxiv.org/abs/2612.01469'>FlexICS: A Flexible Visual Prompting Framework for Training-Free In-Context Segmentation with DINOv3</a></td><td>38</td><td>2</td><td>CV</td><td>DINOv3 기반 training-free in-context segmentation으로 빠르나 incremental임</td></tr>
<tr><td>324</td><td><a href='https://arxiv.org/abs/2612.01812'>SERA: Coupling Representative Selection and Budget Allocation for Video Token Compression</a></td><td>38</td><td>2</td><td>Video</td><td>Video LLM token 압축에서 선택과 budget 할당을 결합함. 효율 개선 중심이라 incremental함</td></tr>
<tr><td>325</td><td><a href='https://arxiv.org/abs/2612.02230'>SAGE: Semantic-Aware Gesture gEneration from Multi-modal Encoders</a></td><td>38</td><td>2</td><td>Generative</td><td>음성 기반 semantic gesture 생성임. 가상 인간 중심임</td></tr>
<tr><td>326</td><td><a href='https://arxiv.org/abs/2612.01362'>Circularly Sliced Transport Couplings for Riemannian Flow Matching</a></td><td>38</td><td>2</td><td>Generative</td><td>Riemannian flow matching의 coupling 탐색을 빠르게 하는 방법임. 이론은 있으나 응용은 단백질과 텍스트 임베딩에 한정됨</td></tr>
<tr><td>327</td><td><a href='https://arxiv.org/abs/2612.02058'>Refresh or Reweight? Two Kinds of Training-Inference Mismatch in LLM Reinforcement Learning</a></td><td>38</td><td>2</td><td>RL</td><td>LLM RL의 학습과 추론 정책 불일치를 lag와 engine 차이로 분해함. 이론 근거는 있으나 LLM 전용임</td></tr>
<tr><td>328</td><td><a href='https://arxiv.org/abs/2612.01178'>Beyond Accuracy: Evaluating Evidence Preservation under Visual Token Pruning in MLLMs</a></td><td>38</td><td>1</td><td>Multimodal</td><td>visual token pruning의 증거 보존 평가 분석으로 평가 관점은 좋으나 로보틱스와 거리가 멈</td></tr>
<tr><td>329</td><td><a href='https://arxiv.org/abs/2612.02451'>Let the Loop Decide: Training-Free Loop-Guided Caching for Looped Diffusion Transformers</a></td><td>38</td><td>1</td><td>Generative</td><td>looped DiT용 training-free 캐싱임. 효율 기법으로 incremental함</td></tr>
<tr><td>330</td><td><a href='https://arxiv.org/abs/2612.01483'>RISE-DMD: Reward-Improved Self-Evolving Distribution Matching Distillation for Black-Box Reward Optimization</a></td><td>38</td><td>1</td><td>Generative</td><td>black-box reward를 DMD 증류에 넣는 방법임. 이미지 생성 reward 최적화 중심임</td></tr>
<tr><td>331</td><td><a href='https://arxiv.org/abs/2612.01942'>KuaFu-Credit: Reward-Penalty Decoupling and Turn-Level Differencing for Credit Assignment in Long-Horizon RL with Lifelong User Memory</a></td><td>38</td><td>1</td><td>RL</td><td>장기 메모리 구축 RL에서 turn 단위 credit assignment를 counterfactual differencing으로 함. 추천 도메인 한정임</td></tr>
<tr><td>332</td><td><a href='https://arxiv.org/abs/2612.02052'>Reusable Latent Reward Interfaces for Diffusion Alignment</a></td><td>38</td><td>1</td><td>Generative</td><td>diffusion alignment용 재사용 가능한 latent reward 인터페이스임. 이미지 생성 한정이고 로봇과 거리 있음</td></tr>
<tr><td>333</td><td><a href='https://arxiv.org/abs/2612.01122'>HandsOffBench: Can Agents Autonomously Complete Everyday Projects from Start to Finish?</a></td><td>38</td><td>1</td><td>AI</td><td>일상 프로젝트 agent 벤치마크, 로봇과 무관함</td></tr>
<tr><td>334</td><td><a href='https://arxiv.org/abs/2612.02084'>Sage-Interaction, an Omni Interaction Model with Agentic Task Delegation</a></td><td>38</td><td>1</td><td>Multimodal</td><td>실시간 상호작용과 위임 omni 모델, 로봇 연결 약함</td></tr>
<tr><td>335</td><td><a href='https://arxiv.org/abs/2612.00530'>When Can One Transformer Use Another Transformer&#x27;s Hidden State?</a></td><td>38</td><td>0</td><td>LG</td><td>transformer 간 hidden state 직접 호환성을 연구함. 흥미로운 분석이나 로봇 무관함</td></tr>
<tr><td>336</td><td><a href='https://arxiv.org/abs/2612.00901'>Lost After the First Sentence: How Fine-Tuning Stores Facts</a></td><td>38</td><td>0</td><td>NLP</td><td>fine-tuning 시 사실 저장 방식 분석, 로봇과 무관함</td></tr>
<tr><td>337</td><td><a href='https://arxiv.org/abs/2612.01740'>Query-Oriented and Reasoning-Aware Perception for Versatile Speech Understanding</a></td><td>38</td><td>0</td><td>Multimodal</td><td>query 지향 음성 이해, 로봇과 무관함</td></tr>
<tr><td>338</td><td><a href='https://arxiv.org/abs/2612.02348'>Investigating Soft Evasive Refusal in LLMs: Distractors Push Models Toward a Steerable Direction</a></td><td>38</td><td>0</td><td>NLP</td><td>distractor가 만드는 soft refusal 방향 steering 분석, 로봇과 무관함</td></tr>
<tr><td>339</td><td><a href='https://arxiv.org/abs/2612.00081'>When to Speculate, When to Learn: Workload-Aware Control for Online Self-Evolving Speculative Decoding</a></td><td>38</td><td>0</td><td>LG</td><td>speculative decoding 온라인 학습 제어, 로봇과 무관함</td></tr>
<tr><td>340</td><td><a href='https://arxiv.org/abs/2612.00339'>Knowledge or Capability? Choosing the Model and Its Document as One Decision</a></td><td>38</td><td>0</td><td>LG</td><td>모델과 문서 선택을 함께 라우팅, 로봇과 무관함</td></tr>
<tr><td>341</td><td><a href='https://arxiv.org/abs/2612.00644'>SpecRouter: Reusable Payoff Prediction for Cost-Aware Speculative Decoding</a></td><td>38</td><td>0</td><td>NLP</td><td>speculative decoding drafter 선택 라우터, 로봇과 무관함</td></tr>
<tr><td>342</td><td><a href='https://arxiv.org/abs/2612.00782'>MolGPF: A Periodic-Table-Wide Generative Pre-trained Flow Model for 3D Molecules</a></td><td>38</td><td>0</td><td>LG</td><td>주기율표 전 범위 3D 분자 flow 모델, 로봇과 무관함</td></tr>
<tr><td>343</td><td><a href='https://arxiv.org/abs/2612.02283'>Anchor: Amortized KV-Cache Compaction for Procedural Skills</a></td><td>38</td><td>0</td><td>NLP</td><td>절차 skill KV cache 압축, 로봇과 무관함</td></tr>
<tr><td>344</td><td><a href='https://arxiv.org/abs/2612.02106'>SCORE: Turning Quantization Perturbations into Multimodal Alignment Gains through Dynamic Routing</a></td><td>36</td><td>1</td><td>Multimodal</td><td>양자화 perturbation을 정렬 이득으로 바꾸는 dynamic routing임. 로봇 무관함</td></tr>
<tr><td>345</td><td><a href='https://arxiv.org/abs/2612.02289'>MASTER: Medical Annotation Skills Transferred from Expert Recordings</a></td><td>36</td><td>1</td><td>Multimodal</td><td>전문가 녹화에서 실행 가능한 annotation skill을 학습해 전이함. demonstration 기반 skill 학습 발상이나 의료 분할 소프트웨어에 한정됨</td></tr>
<tr><td>346</td><td><a href='https://arxiv.org/abs/2612.00302'>DAG-PnP: Plug-and-Play Causal Discovery with Diffusion Priors</a></td><td>36</td><td>1</td><td>LG</td><td>diffusion prior를 쓴 plug-and-play 인과 발견임. 인과 추론 도구이나 로봇 연결 약함</td></tr>
<tr><td>347</td><td><a href='https://arxiv.org/abs/2612.00604'>Benchmarking Continual Learning in Orchestration Agents</a></td><td>36</td><td>1</td><td>NLP</td><td>orchestration agent continual learning 벤치마크, 로봇 연결 약함</td></tr>
<tr><td>348</td><td><a href='https://arxiv.org/abs/2612.00790'>Latent Tools and Latent Context: Grounding Generation in Deterministic Sources</a></td><td>36</td><td>0</td><td>NLP</td><td>서버가 결정론적 소스를 주입하는 grounding, 로봇과 무관함</td></tr>
<tr><td>349</td><td><a href='https://arxiv.org/abs/2612.01543'>Towards LLM-KG Symbiosis for Reducing Factual Hallucinations</a></td><td>36</td><td>0</td><td>NLP</td><td>LLM과 KG 결합 환각 감소, 로봇과 무관함</td></tr>
<tr><td>350</td><td><a href='https://arxiv.org/abs/2612.00082'>Neuro-Symbolic Robotics: Capabilities, Limitations, and Challenges</a></td><td>35</td><td>7</td><td>Embodied AI</td><td>neuro-symbolic 로보틱스 survey임. taxonomy는 있으나 새 방법이나 실험은 없음</td></tr>
<tr><td>351</td><td><a href='https://arxiv.org/abs/2612.00988'>DiffSAM: Differentiable Simulation with Slack-Enabled Artificial Muscles for Co-Designing Musculoskeletal Robots</a></td><td>35</td><td>5</td><td>Robotics</td><td>근육 slack을 허용한 미분 가능 시뮬레이터 DiffSAM임. 1자유도 던지기 과제뿐임</td></tr>
<tr><td>352</td><td><a href='https://arxiv.org/abs/2612.01080'>DUAL-Fusion: A Deep UWB-IMU Adaptive Learning Framework for Robust Indoor Positioning</a></td><td>35</td><td>5</td><td>Robotics</td><td>UWB-IMU 실내 위치추정에 rectified flow 보정을 결합함. 위치추정 특화이고 로봇 학습과 거리 있음</td></tr>
<tr><td>353</td><td><a href='https://arxiv.org/abs/2612.01307'>Anchorless Robot SLAM with UWB Radar: Per-Reflection AoA and Metric Loop Closure</a></td><td>35</td><td>5</td><td>SLAM</td><td>UWB 레이더로 anchorless SLAM과 loop closure를 구현함. 센서 특화이고 454초 단일 기록 평가임</td></tr>
<tr><td>354</td><td><a href='https://arxiv.org/abs/2612.01350'>Reinforcement Learning for Diverse Motion Tracking in Musculoskeletal Simulation with Biased Sampling</a></td><td>35</td><td>5</td><td>RL</td><td>근골격 시뮬레이션 모션 추적에 실패 모션 편향 curriculum을 씀. 방법이 단순하고 범위가 좁음</td></tr>
<tr><td>355</td><td><a href='https://arxiv.org/abs/2612.01925'>Bayesian Expandable Ambient Magnetic Mapping: Continual Learning with a Physics-Constrained Bayesian Neural Network</a></td><td>35</td><td>5</td><td>Mapping</td><td>Maxwell 방정식을 넣은 베이지안 신경망으로 자기장 지도를 continual하게 만듦. 센서 특화 응용임</td></tr>
<tr><td>356</td><td><a href='https://arxiv.org/abs/2612.00420'>A Vision for Hierarchical World Models for City-Scale Intelligence</a></td><td>35</td><td>3</td><td>World Model</td><td>도시 규모 hierarchical world model 비전 논문으로 실험 증거가 없음</td></tr>
<tr><td>357</td><td><a href='https://arxiv.org/abs/2612.00479'>Answer or Abstain? Point-Token Evidence for Frozen 3D-LLMs</a></td><td>35</td><td>2</td><td>Multimodal</td><td>frozen 3D-LLM에 answer/abstain evidence head를 붙이는 작은 module 수준임</td></tr>
<tr><td>358</td><td><a href='https://arxiv.org/abs/2612.01125'>Anchor4D: Geodesic-Aware Attention for Video-Driven Mesh Animation</a></td><td>35</td><td>2</td><td>3D Vision</td><td>영상으로 mesh를 애니메이션하는 geodesic attention으로 그래픽스 응용 중심임</td></tr>
<tr><td>359</td><td><a href='https://arxiv.org/abs/2612.01202'>A Dual Lens on Human Interaction: Grounding Social Video Reasoning with Dense Gaze Dynamics</a></td><td>35</td><td>2</td><td>Multimodal</td><td>시선 dynamics와 사회적 추론을 결합한 MLLM 프레임워크로 HRI와는 약하게 연결됨</td></tr>
<tr><td>360</td><td><a href='https://arxiv.org/abs/2612.02018'>PrevisWorld: Benchmarking Agentic Video Creation through Multi-Level 3D Previsualization</a></td><td>35</td><td>2</td><td>Video</td><td>3D previsualization 기반 agentic 영상 제작 benchmark임. 영상 제작 도메인임</td></tr>
<tr><td>361</td><td><a href='https://arxiv.org/abs/2612.01381'>Self-Consistent Mixture Marginals for Lookahead Active Learning and Experimental Design</a></td><td>35</td><td>2</td><td>LG</td><td>lookahead active learning의 marginal 추정을 self-consistent mixture로 바꿈. 작은 변경이고 로봇 직접 연결 약함</td></tr>
<tr><td>362</td><td><a href='https://arxiv.org/abs/2612.02008'>$δ$-APO: Domain Adaptive Policy Optimization for Large Multimodal Learning</a></td><td>35</td><td>2</td><td>Multimodal</td><td>LMM의 비지도 domain adaptation을 GRPO와 MMD reward로 함. benchmark 중심이고 로봇 연결 약함</td></tr>
<tr><td>363</td><td><a href='https://arxiv.org/abs/2612.00173'>TerminalWorld Multimodal: Agentic Terminal Use Is Visual</a></td><td>35</td><td>1</td><td>Multimodal</td><td>터미널 UI 에이전트 benchmark로 embodied와 거리가 있음</td></tr>
<tr><td>364</td><td><a href='https://arxiv.org/abs/2612.00548'>CityPedia: Mask-Grounded Concept Acquisition for Urban Visual Analysis</a></td><td>35</td><td>1</td><td>Multimodal</td><td>도시 CCTV 영상용 SAE 기반 concept 검색으로 로보틱스와 거리가 멈</td></tr>
<tr><td>365</td><td><a href='https://arxiv.org/abs/2612.00564'>Beyond Perfect Noise Models: Robust Preference Optimization for Vision-Language Alignment</a></td><td>35</td><td>1</td><td>Multimodal</td><td>VLM preference optimization의 noise 강건화로 일반적이고 로보틱스와 거리가 멈</td></tr>
<tr><td>366</td><td><a href='https://arxiv.org/abs/2612.01165'>Approaching the Bit Limit: Lossless Latent Compression with Rate-Verifiable Environments</a></td><td>35</td><td>1</td><td>CV</td><td>rate 검증 가능한 환경에서 latent 압축을 평가하나 통제 환경 중심이고 로보틱스와 거리가 멈</td></tr>
<tr><td>367</td><td><a href='https://arxiv.org/abs/2612.01508'>SemanticStress: A Dose-Controlled Benchmark for Visual-Semantic Grounding</a></td><td>35</td><td>1</td><td>Multimodal</td><td>의미 모순 정도를 단계적으로 통제한 grounding benchmark로 평가 설계는 좋으나 단순 benchmark 기여임</td></tr>
<tr><td>368</td><td><a href='https://arxiv.org/abs/2612.01652'>Echo learning enables biologically plausible temporal credit assignment</a></td><td>35</td><td>1</td><td>LG</td><td>BPTT 없이 시간적 credit assignment를 하는 Echo learning임. 이론적이고 생물학적 타당성 중심임</td></tr>
<tr><td>369</td><td><a href='https://arxiv.org/abs/2612.01902'>PickPack: Scaling Context Extension To Millions Of Tokens With Sparse Attention</a></td><td>35</td><td>1</td><td>NLP</td><td>training-free 수백만 token context 확장임. 결과는 강하나 LLM 전용 엔지니어링임</td></tr>
<tr><td>370</td><td><a href='https://arxiv.org/abs/2612.02368'>Shorter Sequences, Faster Models: Sequence Length Compression as a Stackable Primitive for LLM Training and Inference</a></td><td>35</td><td>1</td><td>NLP</td><td>LLM 입력 sequence 길이를 압축해 학습과 추론을 함께 가속함. 아이디어는 깔끔하나 79M-537M 규모이고 로봇과 거리 있음</td></tr>
<tr><td>371</td><td><a href='https://arxiv.org/abs/2612.00477'>Measuring Session State Recovery for Crashed LLM Agents</a></td><td>35</td><td>1</td><td>NLP</td><td>agent 세션 crash 후 상태 복원 측정, 로봇과 직접 연관 약함</td></tr>
<tr><td>372</td><td><a href='https://arxiv.org/abs/2612.00888'>ArkBench: Can Agents Discover Synergy in Combinatorial Decision Spaces?</a></td><td>35</td><td>1</td><td>AI</td><td>조합 결정 공간에서 agent synergy 벤치마크, 로봇과 무관함</td></tr>
<tr><td>373</td><td><a href='https://arxiv.org/abs/2612.01210'>Multilingual Bulls &amp; Cows: Large Language Models Play Worse Than a Simple Algorithmic Policy</a></td><td>35</td><td>1</td><td>NLP</td><td>Bulls &amp; Cows에서 LLM 의사결정 품질 평가, 로봇과 무관함</td></tr>
<tr><td>374</td><td><a href='https://arxiv.org/abs/2612.01883'>Who Is in the Image? Benchmarking Any Identity Anonymization in Multimodal Large Language Models</a></td><td>35</td><td>1</td><td>Multimodal</td><td>MLLM 임의 identity 익명화 벤치마크, 로봇 연결 약함</td></tr>
<tr><td>375</td><td><a href='https://arxiv.org/abs/2612.02442'>Freehand: The Bitter Lesson Comes to Agent Harnesses</a></td><td>35</td><td>1</td><td>AI</td><td>agent harness의 bitter lesson, 로봇과 무관함</td></tr>
<tr><td>376</td><td><a href='https://arxiv.org/abs/2612.02207'>A generalizable vision-language CT foundation model for real-world clinical utility</a></td><td>35</td><td>0</td><td>Multimodal</td><td>CT vision-language foundation model임. 의료 응용으로 로봇과 무관함</td></tr>
<tr><td>377</td><td><a href='https://arxiv.org/abs/2612.00236'>Fine-Grained Analysis of Adam&#x27;s Implicit Bias Near the Minimizer Manifold</a></td><td>35</td><td>0</td><td>LG</td><td>Adam implicit bias 이론 분석임. 이론 기여이나 로봇 무관함</td></tr>
<tr><td>378</td><td><a href='https://arxiv.org/abs/2612.02380'>Taught Alike, Graded Alike: Why Better Models Make the Same Mistakes</a></td><td>35</td><td>0</td><td>NLP</td><td>모델 오류 상관이 key, teacher, grader에서 생긴다는 평가 분석임. 흥미로우나 로봇과 무관함</td></tr>
<tr><td>379</td><td><a href='https://arxiv.org/abs/2612.00004'>Awareness-Enabled Physics for Missing-Mechanism Discovery in Battery Ageing Dynamics</a></td><td>35</td><td>0</td><td>LG</td><td>배터리 노화 누락 메커니즘 발견, 로봇과 무관함</td></tr>
<tr><td>380</td><td><a href='https://arxiv.org/abs/2612.00126'>Beyond Theorem-Proving: How Hard Are Mathematical Conjectures for AI?</a></td><td>35</td><td>0</td><td>AI</td><td>수학 추측 난이도 정형화, 로봇과 무관함</td></tr>
<tr><td>381</td><td><a href='https://arxiv.org/abs/2612.00347'>Implementation Matters in Monitorability Evaluations</a></td><td>35</td><td>0</td><td>LG</td><td>monitorability 평가 구현 민감성, 로봇과 무관함</td></tr>
<tr><td>382</td><td><a href='https://arxiv.org/abs/2612.00411'>FormalClaw: Reliable Agent Communication through Verification-Grounded Protocol</a></td><td>35</td><td>0</td><td>NLP</td><td>agent 통신 검증 프로토콜, 로봇과 무관함</td></tr>
<tr><td>383</td><td><a href='https://arxiv.org/abs/2612.00527'>PE-SHAP: Causally Interpretable Path-Wise Shapley Explanations</a></td><td>35</td><td>0</td><td>LG</td><td>인과 경로 Shapley 설명, 로봇과 무관함</td></tr>
<tr><td>384</td><td><a href='https://arxiv.org/abs/2612.00676'>Acquire, Preserve, or Abstain: Student-Aware Factual Knowledge Distillation</a></td><td>35</td><td>0</td><td>LG</td><td>학생 인지 사실 지식 distillation, 로봇과 무관함</td></tr>
<tr><td>385</td><td><a href='https://arxiv.org/abs/2612.01132'>Mitigating Knowledge Conflicts in Retrieval-Augmented Generation via Inference-Time Representation Editing</a></td><td>35</td><td>0</td><td>NLP</td><td>RAG 지식 충돌 representation editing, 로봇과 무관함</td></tr>
<tr><td>386</td><td><a href='https://arxiv.org/abs/2612.01133'>AUTOEMBED: Can Coding Agents Train Text Embedding Models?</a></td><td>35</td><td>0</td><td>AI</td><td>coding agent의 임베딩 학습 벤치마크, 로봇과 무관함</td></tr>
<tr><td>387</td><td><a href='https://arxiv.org/abs/2612.01308'>ESAR: How Entropy-Based Methods can improve Hallucination Detection in LLMs</a></td><td>35</td><td>0</td><td>NLP</td><td>entropy 기반 환각 탐지, 로봇과 무관함</td></tr>
<tr><td>388</td><td><a href='https://arxiv.org/abs/2612.01733'>Opinion-Target Memory: Connecting Opinions Across Long-Term Personal Experiences</a></td><td>35</td><td>0</td><td>NLP</td><td>의견-대상 장기 개인 memory, 로봇과 무관함</td></tr>
<tr><td>389</td><td><a href='https://arxiv.org/abs/2612.01742'>Collaborative AI agents uncover compact symbolic patterns in human behaviour</a></td><td>35</td><td>0</td><td>AI</td><td>인간 행동 symbolic 패턴 발견 agent, 로봇과 무관함</td></tr>
<tr><td>390</td><td><a href='https://arxiv.org/abs/2612.02445'>CoRest: Multi-View Image Restoration with Geometric Guidance</a></td><td>34</td><td>2</td><td>3D Vision</td><td>기하 guidance를 쓴 다시점 이미지 복원임. incremental함</td></tr>
<tr><td>391</td><td><a href='https://arxiv.org/abs/2612.01984'>Debiased Cache Hierarchy: Revealing Class Structure and Source Activation in Visual Cache Models</a></td><td>34</td><td>1</td><td>CV</td><td>cache 기반 분류기의 class 구조를 debias함. incremental함</td></tr>
<tr><td>392</td><td><a href='https://arxiv.org/abs/2612.00568'>Quantization Everywhere with Rotated Fourier Surrogate</a></td><td>34</td><td>1</td><td>LG</td><td>회전 Fourier surrogate로 양자화 최적화함. 효율 기법이나 로봇 무관함</td></tr>
<tr><td>393</td><td><a href='https://arxiv.org/abs/2612.00739'>Parity Replay: Recovering Unfiltered Rollouts from Filtered LLM Self-Training Logs</a></td><td>34</td><td>1</td><td>RL</td><td>필터링된 RLVR 로그에서 rollout을 복원함. LLM RL 도구임</td></tr>
<tr><td>394</td><td><a href='https://arxiv.org/abs/2612.01248'>Does Fallacy Detection Prevent Judgment Change in LLMs under Fallacious Persuasion? Internal Representations and Vector Intervention</a></td><td>34</td><td>0</td><td>NLP</td><td>오류 논증 설득과 판단 변화의 내부 표현 분석, 로봇과 무관함</td></tr>
<tr><td>395</td><td><a href='https://arxiv.org/abs/2612.01930'>Language models don&#x27;t add up identities</a></td><td>34</td><td>0</td><td>NLP</td><td>LLM 정체성 결합 분석, 로봇과 무관함</td></tr>
<tr><td>396</td><td><a href='https://arxiv.org/abs/2612.02088'>CHAIR2: Learning Which of a Model&#x27;s Answers to Trust from Designed Questions</a></td><td>34</td><td>0</td><td>NLP</td><td>층별 점수 기반 답변 신뢰 분류, 로봇과 무관함</td></tr>
<tr><td>397</td><td><a href='https://arxiv.org/abs/2612.01770'>Beyond Missing Information: Contamination Control and Cross-State Calibration for Missing-Modality RGB-IR Object Detection</a></td><td>33</td><td>3</td><td>CV</td><td>모달리티 결손 RGB-IR 검출 강건화임. 센서 결손 대응이나 incremental함</td></tr>
<tr><td>398</td><td><a href='https://arxiv.org/abs/2612.01752'>BEVVoting: Multi-View Voting for Weakly Supervised 3D Pedestrian Detection</a></td><td>33</td><td>2</td><td>3D Vision</td><td>다시점 약지도 보행자 3D 검출임. 도메인 특화 incremental 기여임</td></tr>
<tr><td>399</td><td><a href='https://arxiv.org/abs/2612.01873'>HouseBench: Would You Live in a Generated Floor Plan?</a></td><td>33</td><td>2</td><td>Generative</td><td>생성 평면도의 사용성 평가 benchmark임. 건축 도메인이라 로봇 연결 약함</td></tr>
<tr><td>400</td><td><a href='https://arxiv.org/abs/2612.02050'>Revisiting Few-Shot Multimodal Anomaly Detection without Heuristic Pre- and Post-Processing</a></td><td>33</td><td>2</td><td>CV</td><td>RGB+3D few-shot 이상 탐지에서 휴리스틱 제거함. 산업 검사 중심임</td></tr>
<tr><td>401</td><td><a href='https://arxiv.org/abs/2612.01952'>Use What Helps, Ignore What Doesn&#x27;t: Utility-Aware One-Step Diffusion for Reference-Based Super-Resolution</a></td><td>33</td><td>1</td><td>CV</td><td>reference 기반 super-resolution의 one-step diffusion임. 로봇과 무관함</td></tr>
<tr><td>402</td><td><a href='https://arxiv.org/abs/2612.01593'>A Time Series is Worth 24 Features: Reading Time Series Shapes with Sparse Autoencoders</a></td><td>33</td><td>1</td><td>Multimodal</td><td>VLM의 시계열 plot 해석을 sparse autoencoder로 content와 style로 분리함. 해석 가능성 분석이고 범위가 좁음</td></tr>
<tr><td>403</td><td><a href='https://arxiv.org/abs/2612.01670'>Known by Construction: Calibrating Model-State Instruments Against Models Whose State Was Installed, Hidden, or Never Present</a></td><td>33</td><td>1</td><td>LG</td><td>모델 내부 상태 측정 도구를 정답이 알려진 모델로 검증함. 설계는 좋으나 소형 grid 환경 한정임</td></tr>
<tr><td>404</td><td><a href='https://arxiv.org/abs/2612.02036'>SealKV: Accurate Low-Bit KV Compression for Faster LLM Inference</a></td><td>33</td><td>1</td><td>NLP</td><td>trellis 양자화로 KV cache를 저비트 압축함. 시스템 엔지니어링이고 로봇과 거리 있음</td></tr>
<tr><td>405</td><td><a href='https://arxiv.org/abs/2612.00597'>One Construct, Many Names: Synonyms Yield Divergent LLM Judgements</a></td><td>33</td><td>0</td><td>NLP</td><td>동의어에 따른 LLM judge 편차 분석, 로봇과 무관함</td></tr>
<tr><td>406</td><td><a href='https://arxiv.org/abs/2612.01605'>Prompt-Based Speculative Decoding for Grammatical Error Correction</a></td><td>33</td><td>0</td><td>NLP</td><td>문법 오류 교정용 speculative decoding, 로봇과 무관함</td></tr>
<tr><td>407</td><td><a href='https://arxiv.org/abs/2612.01106'>It&#x27;s the Writer, Not the Reader: Why Hidden-State Probes of Code Correctness Weaken on Chat-Format Instruct Models</a></td><td>33</td><td>0</td><td>NLP</td><td>코드 정확도 hidden-state probe 약화 분석, 로봇과 무관함</td></tr>
<tr><td>408</td><td><a href='https://arxiv.org/abs/2612.00362'>Characterization and Modeling of Tire Compliance Effects on the Heading Error of Heavy Skid-Steer Robots Turning in Place</a></td><td>32</td><td>5</td><td>Robotics</td><td>skid-steer 로봇 제자리 회전의 타이어 compliance 모델링임. 좁은 동역학 모델이고 학습 요소 없음</td></tr>
<tr><td>409</td><td><a href='https://arxiv.org/abs/2612.01702'>GRICE: Speaker-Centered Context Construction and Integration for Participant Grounding in Multimodal Social Interaction</a></td><td>32</td><td>2</td><td>Multimodal</td><td>다자 대화에서 화자 지칭 grounding을 다룸. 사회적 상호작용 중심이라 로봇 연결 약함</td></tr>
<tr><td>410</td><td><a href='https://arxiv.org/abs/2612.02386'>PelviSDF: Pelvic Bone Signed Distance Fields from CT for Real-Time Haptics and Surgical Planning</a></td><td>32</td><td>2</td><td>3D Vision</td><td>골반 SDF로 haptics와 수술 계획 지원함. 의료 도메인 특화임</td></tr>
<tr><td>411</td><td><a href='https://arxiv.org/abs/2612.00783'>Label by Looking, Steer by Thinking: Visual Concept Labeling and Intervention</a></td><td>32</td><td>1</td><td>CV</td><td>SAE concept 자동 라벨링과 개입 파이프라인으로 로보틱스와 거리가 멈</td></tr>
<tr><td>412</td><td><a href='https://arxiv.org/abs/2612.00985'>Manina-4B-HD-1.0: Single-Pass Mobile GUI Grounding at a 1,280-Token Visual Budget</a></td><td>32</td><td>1</td><td>Multimodal</td><td>모바일 GUI grounding 모델의 dataset fine-tuning 위주 기술 보고서임</td></tr>
<tr><td>413</td><td><a href='https://arxiv.org/abs/2612.01023'>Continuous Color Equivariance in Log-Odds Space for Robust Image Recognition</a></td><td>32</td><td>1</td><td>CV</td><td>연속 색상 등변성 네트워크로 이론은 깔끔하나 분류 중심임</td></tr>
<tr><td>414</td><td><a href='https://arxiv.org/abs/2612.01956'>Does Stronger CLIP Generalization Transfer to Zero-Shot Anomaly Detection?</a></td><td>32</td><td>1</td><td>CV</td><td>CLIP 일반화가 zero-shot anomaly detection으로 이어지는지 분석함. 범위가 좁음</td></tr>
<tr><td>415</td><td><a href='https://arxiv.org/abs/2612.02323'>A transductive framework for boosting zero-shot out-of-distribution detection</a></td><td>32</td><td>1</td><td>CV</td><td>zero-shot OOD 탐지를 transductive로 개선함. incremental함</td></tr>
<tr><td>416</td><td><a href='https://arxiv.org/abs/2612.02190'>HyperTree: Scalable Unsupervised Hierarchy Discovery in Hyperbolic Space</a></td><td>32</td><td>1</td><td>CV</td><td>hyperbolic 공간에서 비지도 계층 구조를 발견함. 확장성은 있으나 로봇과 무관함</td></tr>
<tr><td>417</td><td><a href='https://arxiv.org/abs/2612.01481'>When Labels Are Not Enough: Diagnosing Multimodal Pragmatic Understanding through Bengali Troll Memes</a></td><td>32</td><td>1</td><td>Multimodal</td><td>벵골어 troll meme 화용 이해 진단, 로봇과 무관함</td></tr>
<tr><td>418</td><td><a href='https://arxiv.org/abs/2612.02145'>Do Models Fail to Understand Images, or Do Benchmarks Fail to Understand Models? Probing Image Utility and Understanding in MNER</a></td><td>32</td><td>1</td><td>Multimodal</td><td>MNER에서 이미지 효용 probing, 로봇과 무관함</td></tr>
<tr><td>419</td><td><a href='https://arxiv.org/abs/2612.01149'>ARM: Aligning Rewards with Metrics for Image Aesthetic Assessment</a></td><td>32</td><td>0</td><td>Multimodal</td><td>미적 평가 RL reward를 지표에 맞추는 방법으로 로보틱스와 무관함</td></tr>
<tr><td>420</td><td><a href='https://arxiv.org/abs/2612.01618'>WeGen2: Native Pixel-Space Modeling for Unified Multimodal Creation</a></td><td>32</td><td>0</td><td>Generative</td><td>대규모 통합 생성 모델 scale-up으로 로보틱스와 무관함</td></tr>
<tr><td>421</td><td><a href='https://arxiv.org/abs/2612.00664'>Scaling Laws for Quantized Neural Computation: Geometry, Synthesis, and Execution</a></td><td>32</td><td>0</td><td>LG</td><td>양자화 신경 연산의 scaling law 이론임. 로봇 무관함</td></tr>
<tr><td>422</td><td><a href='https://arxiv.org/abs/2612.00989'>Speculative Loop: An Empirical Analysis of Draft Depth for Loop Transformers</a></td><td>32</td><td>0</td><td>NLP</td><td>Loop Transformer의 draft depth 실증 분석임. 효율 추론이나 로봇 무관함</td></tr>
<tr><td>423</td><td><a href='https://arxiv.org/abs/2612.01177'>QWER: Quantized Weights and Errors in Reasoning at Three Bits</a></td><td>32</td><td>0</td><td>NLP</td><td>추론 모델의 3-bit 양자화 오류 분석임. 효율 추론이나 로봇 무관함</td></tr>
<tr><td>424</td><td><a href='https://arxiv.org/abs/2612.01267'>How Do RNNs and Transformers Divide Labor in Hybrid Language Models?</a></td><td>32</td><td>0</td><td>NLP</td><td>hybrid 언어 모델에서 RNN과 attention 역할 분담 분석임. 로봇 무관함</td></tr>
<tr><td>425</td><td><a href='https://arxiv.org/abs/2612.01449'>On fast hyperparameter transfer across width and training horizon</a></td><td>32</td><td>0</td><td>LG</td><td>hyperparameter transfer의 이론적 분석임. 엄밀하나 로봇과 무관함</td></tr>
<tr><td>426</td><td><a href='https://arxiv.org/abs/2612.01699'>Delivered Sooner: Learned Brevity Travels With a Reasoning Model&#x27;s Feed-Forward Weights</a></td><td>32</td><td>0</td><td>NLP</td><td>추론 모델의 간결함이 MLP 가중치에 담긴다는 분석임. 흥미로우나 로봇과 무관함</td></tr>
<tr><td>427</td><td><a href='https://arxiv.org/abs/2612.01782'>AlignKV: Exact Evidence Recovery via Future-Use Distillation and Block-Aligned KV Selection</a></td><td>32</td><td>0</td><td>NLP</td><td>KV cache 압축에서 연속 블록 단위로 정확 recall을 보존함. 효율 추론이나 LLM 전용임</td></tr>
<tr><td>428</td><td><a href='https://arxiv.org/abs/2612.00242'>Natural Language Dictionaries: Learning Interpretable Decompositions of LLM Behavior</a></td><td>32</td><td>0</td><td>NLP</td><td>LLM 행동을 자연어 사전으로 분해함. 해석 가능성 연구이고 로봇과 무관함</td></tr>
<tr><td>429</td><td><a href='https://arxiv.org/abs/2612.00486'>CogLLM: Predicting Human Reading Behavior Across Studies with Group-Level Reliability Ceilings</a></td><td>32</td><td>0</td><td>NLP</td><td>인간 읽기 행동 예측 모델, 로봇과 무관함</td></tr>
<tr><td>430</td><td><a href='https://arxiv.org/abs/2612.00868'>Instinct-Reranker: From Ranking to Decisions in Retrieval</a></td><td>32</td><td>0</td><td>NLP</td><td>reranker 점수를 결정용으로 개선, 로봇과 무관함</td></tr>
<tr><td>431</td><td><a href='https://arxiv.org/abs/2612.00750'>Agentic Group Evolution For Frontier Scientific Discovery</a></td><td>32</td><td>0</td><td>AI</td><td>과학 발견용 peer review 멀티 agent, 로봇과 무관함</td></tr>
<tr><td>432</td><td><a href='https://arxiv.org/abs/2612.01038'>Right Fact, Wrong Person: Tracing Shared-Source Retrieval Across Model Scales and Architectures</a></td><td>32</td><td>0</td><td>NLP</td><td>shared-source retrieval 추적, 로봇과 무관함</td></tr>
<tr><td>433</td><td><a href='https://arxiv.org/abs/2612.01078'>From Dilution to Alignment: Understanding and Mitigating Long-Context Safety Degradation</a></td><td>32</td><td>0</td><td>NLP</td><td>긴 context 안전성 저하 완화, 로봇과 무관함</td></tr>
<tr><td>434</td><td><a href='https://arxiv.org/abs/2612.02027'>Trajectory-Cost Optimization for Multi-Stage LLM Routing with Finite-Sample Deployment Guarantees</a></td><td>32</td><td>0</td><td>NLP</td><td>multi-stage LLM 라우팅 보장, 로봇과 무관함</td></tr>
<tr><td>435</td><td><a href='https://arxiv.org/abs/2612.02221'>How Does Reinforcement Learning Select for Model Cognition? A Case Study of Verbalised Evaluation Awareness in Olmo 3</a></td><td>32</td><td>0</td><td>RL</td><td>RL이 평가 인식 사고에 미치는 선택 압력, 로봇과 무관함</td></tr>
<tr><td>436</td><td><a href='https://arxiv.org/abs/2612.00278'>A Miniature Hybrid-Actuated Soft Manipulator with FBG-Based Shape Sensing for Confined Medical Procedures</a></td><td>30</td><td>5</td><td>Robotics</td><td>FBG 형상 센싱을 단 소형 soft manipulator임. 의료용 하드웨어 설계이고 학습 기여 약함</td></tr>
<tr><td>437</td><td><a href='https://arxiv.org/abs/2612.01882'>Diagnosing and Characterizing Actuator Latency and Estimation Mismatch in Low-Cost Servo-Actuated Quadruped Locomotion</a></td><td>30</td><td>5</td><td>Robotics</td><td>저가 사족 로봇의 actuator 지연과 추정 불일치를 진단함. 부정적 결과 위주이고 소규모 하드웨어임</td></tr>
<tr><td>438</td><td><a href='https://arxiv.org/abs/2612.01101'>Exploring Factors in Physical Therapist-Patient Interaction for Neurorehabilitation Robotics</a></td><td>30</td><td>4</td><td>Robotics</td><td>재활 치료사 상호작용의 입력 요인을 재분석함. 소규모 데이터이고 방법 기여 약함</td></tr>
<tr><td>439</td><td><a href='https://arxiv.org/abs/2612.01229'>MetaBioFab: towards a world model for self-building and self-planning biofoundries</a></td><td>30</td><td>3</td><td>Embodied AI</td><td>바이오파운드리 계획용 실험실 world model 개념 시연임. 계산 비교 위주이고 학습 요소 약함</td></tr>
<tr><td>440</td><td><a href='https://arxiv.org/abs/2612.01395'>The 2026 International Planning Competition</a></td><td>30</td><td>3</td><td>AI</td><td>국제 계획 대회 보고서, 새 방법 없음</td></tr>
<tr><td>441</td><td><a href='https://arxiv.org/abs/2612.00863'>Structured Multi-Modal Prompting for Vision-Language Reasoning in Complex Retail Scenes: Out-of-Stock Prediction as a Case Study</a></td><td>30</td><td>2</td><td>Multimodal</td><td>소매 선반 품절 예측용 VLM prompt 설계로 특정 응용 중심임</td></tr>
<tr><td>442</td><td><a href='https://arxiv.org/abs/2612.01532'>Mat-PMG: Addressing Material Ambiguity in Object-Centric PBR Estimation via Part-aware Multimodal Guidance</a></td><td>30</td><td>2</td><td>3D Vision</td><td>object-centric PBR 재질 추정에 part prior를 넣는 module 설계임</td></tr>
<tr><td>443</td><td><a href='https://arxiv.org/abs/2612.01933'>Keeping Targets on Track: Evidence-Grounded Lightweight Infrared-Visible Video Fusion</a></td><td>30</td><td>2</td><td>Video</td><td>적외선-가시광 비디오 융합임. 증거 기반 모듈 개선 수준임</td></tr>
<tr><td>444</td><td><a href='https://arxiv.org/abs/2612.00311'>Boundary Adaptation for Sparse Segmentation Refinement</a></td><td>30</td><td>1</td><td>CV</td><td>분할 마스크 경계 refinement의 incremental 개선임</td></tr>
<tr><td>445</td><td><a href='https://arxiv.org/abs/2612.00627'>Animatable-PIFu: Large-scale Latent Diffusion for Animatable Reconstruction of Clothed Humans from a Single Image</a></td><td>30</td><td>1</td><td>3D Vision</td><td>단일 이미지 착의 인체 복원으로 로보틱스와 거리가 멈</td></tr>
<tr><td>446</td><td><a href='https://arxiv.org/abs/2612.01118'>DocGallery: Diagnosing Multi-Hop Visual Reasoning in Rich Documents</a></td><td>30</td><td>1</td><td>Multimodal</td><td>문서 multi-hop 추론 benchmark로 로보틱스와 거리가 멈</td></tr>
<tr><td>447</td><td><a href='https://arxiv.org/abs/2612.01602'>SteerSlider: Continuous Appearance Editing of 3D Assets</a></td><td>30</td><td>1</td><td>3D Vision</td><td>3D asset 외형 slider 편집으로 그래픽스 응용임</td></tr>
<tr><td>448</td><td><a href='https://arxiv.org/abs/2612.01780'>ScaleTrojan: Uncovering Backdoor Vulnerability in Visual Autoregressive Text-to-Image Generation</a></td><td>30</td><td>1</td><td>Generative</td><td>VAR text-to-image 모델 backdoor 공격 연구임. 로봇 무관함</td></tr>
<tr><td>449</td><td><a href='https://arxiv.org/abs/2612.01826'>Fit-o3: Spatio-Temporally Grounded Action Quality Assessment in Fitness Videos</a></td><td>30</td><td>1</td><td>Video</td><td>피트니스 영상 action quality assessment임. 로봇 연결 약함</td></tr>
<tr><td>450</td><td><a href='https://arxiv.org/abs/2612.02039'>Point2RBox++: Revisiting Point-Supervised Oriented Object Detection</a></td><td>30</td><td>1</td><td>CV</td><td>point 지도 oriented object detection임. incremental함</td></tr>
<tr><td>451</td><td><a href='https://arxiv.org/abs/2612.01377'>Geometric Subspace Learning for Domain Generalization</a></td><td>30</td><td>1</td><td>CV</td><td>domain generalization regularizer를 학습 비용만 늘려 적용함. DomainBed 점수 개선 위주임</td></tr>
<tr><td>452</td><td><a href='https://arxiv.org/abs/2612.01445'>From Subspaces to Manifolds: Local Range-Null Decompositions for Domain Generalization</a></td><td>30</td><td>1</td><td>CV</td><td>frozen DINOv3 임베딩 위의 국소 range-null 분해 domain generalization임. benchmark 평균 개선 폭이 작음</td></tr>
<tr><td>453</td><td><a href='https://arxiv.org/abs/2612.02199'>STORK: STeps Or Reduced-precision Kernels?</a></td><td>30</td><td>1</td><td>Generative</td><td>양자화 diffusion에서 step 수와 정밀도 trade-off를 이론과 실험으로 분석함. 결과 상당수가 null임</td></tr>
<tr><td>454</td><td><a href='https://arxiv.org/abs/2612.02448'>Sequence-Level Score Centering Stabilizes Off-Policy LLM Reinforcement Learning</a></td><td>30</td><td>1</td><td>RL</td><td>sequence 수준 RL의 off-policy drift를 score centering으로 줄임. LLM RL 안정화 기법임</td></tr>
<tr><td>455</td><td><a href='https://arxiv.org/abs/2612.00323'>GLIMPSE: Grounding LLM Agents In Live Map Services through Probing, Sampling, and Execution</a></td><td>30</td><td>1</td><td>NLP</td><td>지도 서비스 grounding LLM agent, 로봇과 무관함</td></tr>
<tr><td>456</td><td><a href='https://arxiv.org/abs/2612.00438'>DRIFT: Unsupervised Unlearnable Segmentation via Semantic Structure Disruption</a></td><td>30</td><td>1</td><td>CV</td><td>분할 대상 unlearnable example 생성, 로봇과 무관함</td></tr>
<tr><td>457</td><td><a href='https://arxiv.org/abs/2612.00112'>One RING to Unlearn Them All: Concept Erasure from the Consensus of Unlearned Models</a></td><td>30</td><td>0</td><td>Generative</td><td>SAE 기반 concept erasure 방법으로 로보틱스와 무관함</td></tr>
<tr><td>458</td><td><a href='https://arxiv.org/abs/2612.00292'>SigMI: Sigmoid Contrastive Models Estimate Pointwise Mutual Information</a></td><td>30</td><td>0</td><td>LG</td><td>sigmoid contrastive 모델과 PMI 연결 이론이나 의료영상 registration에 응용되어 로보틱스와 무관함</td></tr>
<tr><td>459</td><td><a href='https://arxiv.org/abs/2612.00983'>Let Diffusion Turn to Fidelity: A One-Step x-Prediction Diffusion Model for Faithful Real-World Image Super-Resolution</a></td><td>30</td><td>0</td><td>Generative</td><td>one-step diffusion super-resolution 개선으로 로보틱스와 무관함</td></tr>
<tr><td>460</td><td><a href='https://arxiv.org/abs/2612.01739'>PhantomGate: A compute-matched test of when unlabeled video pays off in surgical instrument segmentation</a></td><td>30</td><td>0</td><td>CV</td><td>compute-matched control로 self-training의 phantom gain을 가려내는 방법론임. 엄밀하나 수술 도구 분할에 한정됨</td></tr>
<tr><td>461</td><td><a href='https://arxiv.org/abs/2612.02112'>Local Background Fitting for Reference-Based Localization of Generative Image Edits</a></td><td>30</td><td>0</td><td>CV</td><td>생성 편집 영역 국소화 포렌식임. 로봇 무관함</td></tr>
<tr><td>462</td><td><a href='https://arxiv.org/abs/2612.02439'>Agent2Figure: Evidence-Grounded Scientific Figure Generation via Geometry Compilation to Editable Vectors</a></td><td>30</td><td>0</td><td>Generative</td><td>과학 논문 figure 생성 agent임. 로봇 무관함</td></tr>
<tr><td>463</td><td><a href='https://arxiv.org/abs/2612.00003'>Sparse Autoencoders Find Causal, Lineage-Specific Context Features in Chromatin Foundation Models</a></td><td>30</td><td>0</td><td>LG</td><td>염색질 foundation model에 SAE를 적용함. 생물학 특화임</td></tr>
<tr><td>464</td><td><a href='https://arxiv.org/abs/2612.00274'>Tracing the Decline in Harmful-Prompt Refusal During Post-Training</a></td><td>30</td><td>0</td><td>NLP</td><td>post-training 중 유해 prompt 거부율 하락 추적임. 로봇 무관함</td></tr>
<tr><td>465</td><td><a href='https://arxiv.org/abs/2612.00450'>Espalier: Sparse Causal Interfaces from Joint First-Order Geometry</a></td><td>30</td><td>0</td><td>LG</td><td>circuit discovery 평가를 인과 interface로 재정의함. 해석가능성 연구임</td></tr>
<tr><td>466</td><td><a href='https://arxiv.org/abs/2612.01629'>Few Anomaly Labels Are Better Spent on Training Than on Detector Selection</a></td><td>30</td><td>0</td><td>LG</td><td>소수 anomaly label은 detector 선택보다 학습에 쓰는 편이 낫다는 실증임. tabular 한정이고 로봇과 무관함</td></tr>
<tr><td>467</td><td><a href='https://arxiv.org/abs/2612.01990'>RIVET: Router-Informed, Verifier-Guided Expert Tailoring for MoE Self-Speculative Decoding</a></td><td>30</td><td>0</td><td>NLP</td><td>MoE용 training-free self-speculative decoding임. 속도 1.55배이고 로봇과 무관함</td></tr>
<tr><td>468</td><td><a href='https://arxiv.org/abs/2612.00199'>Benchmarking Neural Networks on Formal Language Classes</a></td><td>30</td><td>0</td><td>NLP</td><td>신경망의 형식 언어 클래스 인식 능력 benchmark임. 로봇과 무관함</td></tr>
<tr><td>469</td><td><a href='https://arxiv.org/abs/2612.00398'>Learning Latent Moral Endorsement</a></td><td>30</td><td>0</td><td>NLP</td><td>도덕 기반 이론 응답의 잠재 변수 모델링, 로봇과 무관함</td></tr>
<tr><td>470</td><td><a href='https://arxiv.org/abs/2612.00801'>Tree-Constrained Adaptive Coverage Search for Knowledge Extraction Attacks against Retrieval-Augmented Generation</a></td><td>30</td><td>0</td><td>NLP</td><td>RAG 지식 추출 공격 탐색법, 로봇과 무관함</td></tr>
<tr><td>471</td><td><a href='https://arxiv.org/abs/2612.01176'>Human-like recursion difficulty without human-like memory constraints</a></td><td>30</td><td>0</td><td>NLP</td><td>재귀 구문 난이도의 인간 유사성 분석, 로봇과 무관함</td></tr>
<tr><td>472</td><td><a href='https://arxiv.org/abs/2612.01735'>Explainable Oracle Bone Script Recognition via Multimodal Pictographic Reasoning</a></td><td>30</td><td>0</td><td>Multimodal</td><td>갑골문 인식 멀티모달 데이터셋, 로봇과 무관함</td></tr>
<tr><td>473</td><td><a href='https://arxiv.org/abs/2612.02065'>Not All Evidence Is Equal: Source-Sensitive Calibration in Large Language Models</a></td><td>30</td><td>0</td><td>NLP</td><td>출처 민감 calibration 평가, 로봇과 무관함</td></tr>
<tr><td>474</td><td><a href='https://arxiv.org/abs/2612.00825'>How Does Soft Context Compression Adapt to New Knowledge? Test-Time Refinement on Top of Supervised Training</a></td><td>30</td><td>0</td><td>NLP</td><td>soft context 압축의 test-time refinement, 로봇과 무관함</td></tr>
<tr><td>475</td><td><a href='https://arxiv.org/abs/2612.01076'>Do AI Systems Zone Out? Functional Homeostasis and Graceful Degradation in LLM Agents under Cognitive Load</a></td><td>30</td><td>0</td><td>NLP</td><td>LLM agent 인지 부하 항상성 비유 분석, 로봇과 무관함</td></tr>
<tr><td>476</td><td><a href='https://arxiv.org/abs/2612.01085'>Where Greedy Evaluation Noise Comes From: Request Order, Compile Cache, Device, and Server State in vLLM on Blackwell GPUs</a></td><td>30</td><td>0</td><td>LG</td><td>vLLM greedy 평가 noise 원인 분석, 로봇과 무관함</td></tr>
<tr><td>477</td><td><a href='https://arxiv.org/abs/2612.01141'>LAIF: Autoresearch for the Rest of Us. A Framework for Open Computational Problems, with its Results of October and November 2026</a></td><td>30</td><td>0</td><td>AI</td><td>autoresearch 프레임워크 보고, 로봇과 무관함</td></tr>
<tr><td>478</td><td><a href='https://arxiv.org/abs/2612.01860'>RectifyFlow: Plan Upfront, Rectify Selectively for Cost-Efficient Edge-Cloud Tool-Using Agents</a></td><td>30</td><td>0</td><td>NLP</td><td>edge-cloud tool agent 비용 절감, 로봇과 무관함</td></tr>
<tr><td>479</td><td><a href='https://arxiv.org/abs/2612.01881'>EnterpriseSim: A Transactional Gym and Benchmark for AI Agent Reliability</a></td><td>30</td><td>0</td><td>AI</td><td>기업 agent 신뢰성 gym, 로봇과 무관함</td></tr>
<tr><td>480</td><td><a href='https://arxiv.org/abs/2612.01959'>Self-Validating Heuristics: Reliable Delivery under Distribution Shift in Language-Model-Driven Online Heuristic Design</a></td><td>30</td><td>0</td><td>AI</td><td>분포 변화에서 heuristic 자기 검증, 로봇과 무관함</td></tr>
<tr><td>481</td><td><a href='https://arxiv.org/abs/2612.01976'>D-ACR: Dialogue-Aware Context Retrieval for Long-Term Conversational Memory</a></td><td>30</td><td>0</td><td>NLP</td><td>대화 memory 검색, 로봇과 무관함</td></tr>
<tr><td>482</td><td><a href='https://arxiv.org/abs/2612.02437'>Evaluating Open-Ended Decision-Making with LLM-as-Environment</a></td><td>30</td><td>0</td><td>NLP</td><td>LLM-as-environment 개방형 결정 평가, 로봇과 무관함</td></tr>
<tr><td>483</td><td><a href='https://arxiv.org/abs/2612.01504'>EAG: Evidence-Authority Governance for Assistive Robot Delivery</a></td><td>28</td><td>5</td><td>Robotics</td><td>보조 로봇 배송 재개 판단용 evidence 규칙 계층임. 개선 폭이 작고 timer로 대체됨을 스스로 보임</td></tr>
<tr><td>484</td><td><a href='https://arxiv.org/abs/2612.00726'>Rest-to-rest time-optimal trajectories for differential drive vehicles with bounded wheel accelerations: finite switching, switch patterns and a numerical synthesis</a></td><td>28</td><td>4</td><td>Robotics</td><td>차동 구동 차량의 시간 최적 궤적 switching 이론임. 엄밀하나 학습과 무관한 제어 이론임</td></tr>
<tr><td>485</td><td><a href='https://arxiv.org/abs/2612.01479'>AV-Sim: a fully customizable Audio-Visual Simulator</a></td><td>28</td><td>4</td><td>Robotics</td><td>오디오-비주얼 자율주행 시뮬레이터임. 도구 논문이고 방법 novelty 약함</td></tr>
<tr><td>486</td><td><a href='https://arxiv.org/abs/2612.02276'>BlockDTW: Efficient, Parallel and Differentiable Time-Series Alignment for Neural Learning Systems</a></td><td>28</td><td>2</td><td>LG</td><td>병렬 미분 가능 DTW인 BlockDTW임. 시계열 정렬 loss로 쓸 수 있으나 응용이 EEG와 UCR임</td></tr>
<tr><td>487</td><td><a href='https://arxiv.org/abs/2612.00266'>MotionX: Motion Deblurring through Exposure Decomposition</a></td><td>28</td><td>1</td><td>CV</td><td>단일 이미지 motion deblurring으로 로보틱스와 거리가 멈</td></tr>
<tr><td>488</td><td><a href='https://arxiv.org/abs/2612.00451'>BlurQuery: Blur in Physical Pixels as an Acquisition Test for Vision Models</a></td><td>28</td><td>1</td><td>CV</td><td>물리 픽셀 단위 blur 추정으로 병리 영상 중심이며 로보틱스와 거리가 멈</td></tr>
<tr><td>489</td><td><a href='https://arxiv.org/abs/2612.00491'>ShiftBench: A Robustness Benchmark for Industrial Visual Anomaly Detection under Distribution Shift</a></td><td>28</td><td>1</td><td>CV</td><td>산업용 이상탐지 robustness benchmark로 단순 benchmark 기여임</td></tr>
<tr><td>490</td><td><a href='https://arxiv.org/abs/2612.00535'>QUADify: Extracting Meshes with Pixel-level Details and Materials from Images</a></td><td>28</td><td>1</td><td>3D Vision</td><td>이미지에서 quad mesh를 추출하는 그래픽스 응용으로 오래된 CVPR 2024 논문이며 로보틱스와 거리가 멈</td></tr>
<tr><td>491</td><td><a href='https://arxiv.org/abs/2612.00656'>Seeing Only What Exists: Visibility-Aware Contrastive Learning for Concept-Level Hallucination in Vision-Language Models</a></td><td>28</td><td>1</td><td>Multimodal</td><td>CLIP concept 환각을 줄이는 contrastive 미세조정으로 작은 데이터셋 중심 incremental임</td></tr>
<tr><td>492</td><td><a href='https://arxiv.org/abs/2612.00925'>Beyond Routing: Calibrated Class Evidence from Frozen Features for Rehearsal-Free Domain-Incremental Learning</a></td><td>28</td><td>1</td><td>LG</td><td>rehearsal-free domain-incremental 학습의 readout 보정으로 분류 중심임</td></tr>
<tr><td>493</td><td><a href='https://arxiv.org/abs/2612.01026'>Not Just Fighting Back, But Aiming Right: Direction-Aware Test-Time Counterattacks for Robust Vision-Language Models</a></td><td>28</td><td>1</td><td>Multimodal</td><td>CLIP test-time counterattack에 방향성을 더하는 plug-in module로 incremental임</td></tr>
<tr><td>494</td><td><a href='https://arxiv.org/abs/2612.01190'>ARLIFT: Training-Free Resolution Extrapolation for Few-Step Autoregressive Video Generation</a></td><td>28</td><td>1</td><td>Video</td><td>자기회귀 video 생성의 해상도 외삽 training-free 기법으로 로보틱스와 거리가 멈</td></tr>
<tr><td>495</td><td><a href='https://arxiv.org/abs/2612.01512'>Splatialize: Lifting Monocular Video to Real-Time Spatial Video in Minutes</a></td><td>28</td><td>1</td><td>3D Vision</td><td>단안 영상을 VR용 4DGS로 올리는 응용이며 로보틱스와 거리가 멈</td></tr>
<tr><td>496</td><td><a href='https://arxiv.org/abs/2612.01546'>Antithetic Flow-Matching Residuals for Multi-Class Anomaly Detection</a></td><td>28</td><td>1</td><td>CV</td><td>flow matching 잔차 기반 산업 이상탐지로 incremental임</td></tr>
<tr><td>497</td><td><a href='https://arxiv.org/abs/2612.01706'>Confidence Calibration Across Tiling Configurations in Sliced Object Detection</a></td><td>28</td><td>1</td><td>CV</td><td>sliced detection의 confidence calibration 분석임. 범위가 좁고 로봇 관련성 낮음</td></tr>
<tr><td>498</td><td><a href='https://arxiv.org/abs/2612.01937'>Different Threats Leave Different Traces: Conformal Multi-Expert Detection of Adversarial Attacks on Detection Transformers</a></td><td>28</td><td>1</td><td>CV</td><td>DETR 적대 공격을 conformal 방식으로 탐지함. 로봇 무관함</td></tr>
<tr><td>499</td><td><a href='https://arxiv.org/abs/2612.02148'>Feature Suppression for Black-Box Vanishing Adversarial Attack in Object Detection</a></td><td>28</td><td>1</td><td>CV</td><td>검출기 black-box 적대 공격임. incremental함</td></tr>
<tr><td>500</td><td><a href='https://arxiv.org/abs/2612.02212'>Enhancing Transferability of Targeted Adversarial Attacks for Object Detection</a></td><td>28</td><td>1</td><td>CV</td><td>검출기 targeted 적대 공격 전이성 향상임. incremental함</td></tr>
<tr><td>501</td><td><a href='https://arxiv.org/abs/2612.00246'>It Cancels: $O(r^2)$ Cholesky Updates for Whitened Operators</a></td><td>28</td><td>1</td><td>LG</td><td>whitened operator의 Cholesky update 비용 개선임. 수치 기법으로 범위가 좁음</td></tr>
<tr><td>502</td><td><a href='https://arxiv.org/abs/2612.00269'>Decoupling Temporal Memory from Representational Width in Vector-Symbolic Computing via Legendre Memory</a></td><td>28</td><td>1</td><td>LG</td><td>Legendre memory로 hyperdimensional computing의 시간 기억을 분리함. 이론 성격이 강함</td></tr>
<tr><td>503</td><td><a href='https://arxiv.org/abs/2612.01030'>Supervised Hebbian Class Networks: Regression Without Backpropagation</a></td><td>28</td><td>1</td><td>LG</td><td>역전파 없는 Hebbian regression임. 소규모 설정임</td></tr>
<tr><td>504</td><td><a href='https://arxiv.org/abs/2612.01077'>What&#x27;s in the Bottle? A Survey and Roadmap of Concept Bottleneck Models</a></td><td>28</td><td>1</td><td>LG</td><td>concept bottleneck model survey임. 로봇 연결 약함</td></tr>
<tr><td>505</td><td><a href='https://arxiv.org/abs/2612.01389'>Less Random, More Incoherent: Greedy Hadamard Alignment for LLM Quantization</a></td><td>28</td><td>1</td><td>NLP</td><td>LLM 양자화용 Hadamard 정렬 기법임. 효율 추론이나 로봇 문제와 거리 있음</td></tr>
<tr><td>506</td><td><a href='https://arxiv.org/abs/2612.01823'>Dual-Band Attention: Efficient LLM Inference With Lightweight Block Sparsity Estimation</a></td><td>28</td><td>1</td><td>NLP</td><td>training-free 동적 sparse attention으로 prefill 가속함. 엔지니어링 성격이고 로봇 연결 약함</td></tr>
<tr><td>507</td><td><a href='https://arxiv.org/abs/2612.02307'>Compressing Gated DeltaNet States with a Shared Value Basis and an Adaptive Residual</a></td><td>28</td><td>1</td><td>NLP</td><td>Gated DeltaNet 상태를 공유 basis로 압축함. 효율 추론이나 LLM 전용임</td></tr>
<tr><td>508</td><td><a href='https://arxiv.org/abs/2612.00012'>When Road IDs Do Not Transfer: Road-Set-Adaptive Trajectory Recovery Across Cities</a></td><td>28</td><td>1</td><td>LG</td><td>도시 간 궤적 복원, 로봇과 무관함</td></tr>
<tr><td>509</td><td><a href='https://arxiv.org/abs/2612.00055'>Same Storm, Two Satellites: Measuring Acquisition Sensitivity in Learned Tropical Cyclone Intensity Estimates</a></td><td>28</td><td>0</td><td>CV</td><td>위성 간 태풍 강도 추정 불일치 분석으로 로보틱스와 거리가 멀고 workshop 수준임</td></tr>
<tr><td>510</td><td><a href='https://arxiv.org/abs/2612.01052'>MSO-Diff: Tuning-Free Controlled Multi-Subject and Multi-Object Personalization in Text-to-Image Diffusion Models</a></td><td>28</td><td>0</td><td>Generative</td><td>다중 대상 personalization attention 라우팅으로 로보틱스와 무관함</td></tr>
<tr><td>511</td><td><a href='https://arxiv.org/abs/2612.01162'>NegSep: Analyzing and Mitigating Background Shortcuts in Negative-Label Zero-Shot OOD Detection</a></td><td>28</td><td>0</td><td>Multimodal</td><td>zero-shot OOD 탐지의 negative label 분리로 incremental임</td></tr>
<tr><td>512</td><td><a href='https://arxiv.org/abs/2612.01271'>Mixture-of-Hierarchical Experts: Optimized Mamba Architecture for Vision Diffusion</a></td><td>28</td><td>0</td><td>Generative</td><td>Mamba 기반 diffusion backbone 설계 개선으로 로보틱스와 무관함</td></tr>
<tr><td>513</td><td><a href='https://arxiv.org/abs/2612.02047'>ReliableSAM-RS: Learning When and How to Repair Remote Sensing Masks</a></td><td>28</td><td>0</td><td>CV</td><td>원격탐사 SAM mask 보정임. 도메인 특화임</td></tr>
<tr><td>514</td><td><a href='https://arxiv.org/abs/2612.00002'>Slate-ANN: A Scalable Locality-Aware Traversal Engine for Disk-Backed Approximate Nearest Neighbor Search</a></td><td>28</td><td>0</td><td>LG</td><td>디스크 기반 ANN 검색 엔진임. 시스템 최적화로 로봇 무관함</td></tr>
<tr><td>515</td><td><a href='https://arxiv.org/abs/2612.00222'>Superposition and Adversarial Robustness Under Controlled Scale</a></td><td>28</td><td>0</td><td>LG</td><td>superposition과 adversarial robustness 측정 불일치 분석임. 이론적 해석 연구임</td></tr>
<tr><td>516</td><td><a href='https://arxiv.org/abs/2612.00235'>Confident, Not Calibrated: Auditing System-One Decision Models and LLMs for Automated Triage</a></td><td>28</td><td>0</td><td>LG</td><td>자동 triage 결정 모델의 calibration 감사임. 로봇 무관함</td></tr>
<tr><td>517</td><td><a href='https://arxiv.org/abs/2612.00282'>FROST: A Free-Energy Framework for Reducing Capability Transfer Under Black-Box Querying</a></td><td>28</td><td>0</td><td>LG</td><td>black-box 질의 기반 distillation을 막는 antidistillation임. 로봇 무관함</td></tr>
<tr><td>518</td><td><a href='https://arxiv.org/abs/2612.00293'>Bilevel Optimization of Acyclicity Penalties for DAG Learning</a></td><td>28</td><td>0</td><td>LG</td><td>DAG 학습 acyclicity penalty의 bilevel 최적화임. 구조 학습 도구임</td></tr>
<tr><td>519</td><td><a href='https://arxiv.org/abs/2612.00301'>Recurrence Strikes Back: Efficient Neural Decoding Beyond Transformers</a></td><td>28</td><td>0</td><td>LG</td><td>오류 정정 디코더를 recurrence로 효율화함. 로봇 무관함</td></tr>
<tr><td>520</td><td><a href='https://arxiv.org/abs/2612.00439'>Representations + Lie Algebra = Explanations</a></td><td>28</td><td>0</td><td>LG</td><td>Lie algebra로 GNN 설명 방법을 구성함. 이론 성격이고 로봇 무관함</td></tr>
<tr><td>521</td><td><a href='https://arxiv.org/abs/2612.00458'>Sparse Importance Is Not a Sparse Decomposition: A Routing-Consistency Check for Parameter Decomposition</a></td><td>28</td><td>0</td><td>LG</td><td>parameter decomposition의 routing 일관성 점검임. 해석가능성 연구임</td></tr>
<tr><td>522</td><td><a href='https://arxiv.org/abs/2612.00534'>WADE: Wasserstein Distributional Alignment for Knowledge Erasure in LLMs</a></td><td>28</td><td>0</td><td>NLP</td><td>LLM unlearning을 Wasserstein 정렬로 수행함. 로봇 무관함</td></tr>
<tr><td>523</td><td><a href='https://arxiv.org/abs/2612.00549'>Recovering LoRA Adapter Weights from Log-Probabilities</a></td><td>28</td><td>0</td><td>NLP</td><td>log-probability에서 LoRA 가중치를 복원하는 공격임. 로봇 무관함</td></tr>
<tr><td>524</td><td><a href='https://arxiv.org/abs/2612.00738'>Cognitive Chunking in Digital Brains? Function-Specific Expert Sets in Mixture of Experts Language Models (Preliminary Report)</a></td><td>28</td><td>0</td><td>NLP</td><td>MoE 언어 모델 expert 집합의 기능 특화 분석임. 로봇 무관함</td></tr>
<tr><td>525</td><td><a href='https://arxiv.org/abs/2612.00761'>Knowing Without Saying: How Contextual Evidence Survives but Fails to Surface in Transformers</a></td><td>28</td><td>0</td><td>NLP</td><td>맥락 근거가 내부에 있으나 출력에 반영되지 않는 현상 분석임. 로봇 무관함</td></tr>
<tr><td>526</td><td><a href='https://arxiv.org/abs/2612.00787'>Extending Difference-in-Means Activation Steering with Reference Points and Covariance Structure</a></td><td>28</td><td>0</td><td>NLP</td><td>difference-in-means activation steering 확장임. incremental함</td></tr>
<tr><td>527</td><td><a href='https://arxiv.org/abs/2612.00816'>AdaDual: Adaptive Dual Guidance for Constrained Discrete Diffusion</a></td><td>28</td><td>0</td><td>Generative</td><td>제약 이산 diffusion의 dual guidance임. 로봇 무관함</td></tr>
<tr><td>528</td><td><a href='https://arxiv.org/abs/2612.00974'>NNbench: Benchmarking White-Box Interpretability Systems</a></td><td>28</td><td>0</td><td>NLP</td><td>white-box 해석가능성 시스템 benchmark임. 로봇 무관함</td></tr>
<tr><td>529</td><td><a href='https://arxiv.org/abs/2612.01288'>CARVE: Efficient Cache-Fused RAG with Task-Aware Recomputation and KV-Scaling</a></td><td>28</td><td>0</td><td>NLP</td><td>RAG KV cache 융합 효율화임. incremental함</td></tr>
<tr><td>530</td><td><a href='https://arxiv.org/abs/2612.01578'>Beyond Point-wise Matching: Diversity-Aware Data Selection for Instruction Tuning via Gradient Subspace Optimization</a></td><td>28</td><td>0</td><td>NLP</td><td>instruction tuning 데이터 선택에 diversity를 반영함. 점진적 개선이고 로봇과 무관함</td></tr>
<tr><td>531</td><td><a href='https://arxiv.org/abs/2612.01664'>BitState: Language Modeling with Binary Parameters and Discrete States</a></td><td>28</td><td>0</td><td>NLP</td><td>1-bit 파라미터와 이산 상태만 쓰는 언어 모델임. 규모가 작고 로봇과 거리 있음</td></tr>
<tr><td>532</td><td><a href='https://arxiv.org/abs/2612.01701'>On the Statistical Convergence of Discrete Diffusion Models</a></td><td>28</td><td>0</td><td>Generative</td><td>discrete diffusion 통계적 수렴 이론임. 이론 기여이고 응용 검증은 합성 데이터뿐임</td></tr>
<tr><td>533</td><td><a href='https://arxiv.org/abs/2612.02327'>A PAC Theory of Post-Training: Feasibility, Compounding, and Internalization</a></td><td>28</td><td>0</td><td>NLP</td><td>post-training의 PAC 이론임. 이론 정리는 흥미로우나 로봇과 무관함</td></tr>
<tr><td>534</td><td><a href='https://arxiv.org/abs/2612.00404'>AIDetx2: Lightweight and Explainable Detection of AI-Generated Text</a></td><td>28</td><td>0</td><td>NLP</td><td>경량 AI 생성 텍스트 탐지기, 로봇과 무관한 incremental 작업임</td></tr>
<tr><td>535</td><td><a href='https://arxiv.org/abs/2612.00679'>Gaze-Only Reading-Goal Classification via Knowledge Distillation From a Word-Aligned Teacher</a></td><td>28</td><td>0</td><td>NLP</td><td>시선 기반 읽기 목적 분류 distillation, 로봇과 무관함</td></tr>
<tr><td>536</td><td><a href='https://arxiv.org/abs/2612.01115'>Do Better Syllable Boundaries Improve Pure Spoken Language Models?</a></td><td>28</td><td>0</td><td>NLP</td><td>음절 경계가 spoken LM에 미치는 영향, 로봇과 무관함</td></tr>
<tr><td>537</td><td><a href='https://arxiv.org/abs/2612.01164'>Recoverability Is Not Rule Learning: A Diagnostic Framework for Phonological Probing of Speech SSL Models</a></td><td>28</td><td>0</td><td>NLP</td><td>음성 SSL 음운 probing 진단, 로봇과 무관함</td></tr>
<tr><td>538</td><td><a href='https://arxiv.org/abs/2612.01849'>Dr.EMO: De-biased Reward Optimization for Emotionally Expressive Text-to-Speech</a></td><td>28</td><td>0</td><td>NLP</td><td>감정 TTS reward 편향 제거, 로봇과 무관함</td></tr>
<tr><td>539</td><td><a href='https://arxiv.org/abs/2612.01891'>TranscribePsy-250M: Pareto-Optimal Multilingual Speech Recognition for On-Device Use</a></td><td>28</td><td>0</td><td>NLP</td><td>온디바이스 다국어 ASR 모델, 로봇과 무관함</td></tr>
<tr><td>540</td><td><a href='https://arxiv.org/abs/2612.00409'>Source Exclusion and Datamarking in Scientific Claim Verification under Prompt Injection</a></td><td>28</td><td>0</td><td>NLP</td><td>prompt injection 하 주장 검증 source 제외, 로봇과 무관함</td></tr>
<tr><td>541</td><td><a href='https://arxiv.org/abs/2612.00457'>LGSA: Cross-Scale Graph Domain Adaptation via Local-Global Structural Alignment</a></td><td>28</td><td>0</td><td>LG</td><td>그래프 domain adaptation 정렬, 로봇과 무관함</td></tr>
<tr><td>542</td><td><a href='https://arxiv.org/abs/2612.00610'>Higher-Order Symbolic Guidance for Faithful LLM Reasoning: A Neuro-Symbolic Approach to Team-Level Behavioral Prediction</a></td><td>28</td><td>0</td><td>NLP</td><td>신경-기호 팀 행동 예측, 로봇과 무관함</td></tr>
<tr><td>543</td><td><a href='https://arxiv.org/abs/2612.00693'>Can Coding-Agent Leaderboards Tell Whether a Harness Advantage Is Model-Specific? An Audit of Terminal-Bench and SWE-bench</a></td><td>28</td><td>0</td><td>NLP</td><td>coding agent leaderboard 감사, 로봇과 무관함</td></tr>
<tr><td>544</td><td><a href='https://arxiv.org/abs/2612.00967'>The Slippery Slope: Dose-Controlled Measurement of Reward-Gaming Behavior in a Small Language Model</a></td><td>28</td><td>0</td><td>NLP</td><td>reward gaming 용량 의존 측정, 로봇과 무관함</td></tr>
<tr><td>545</td><td><a href='https://arxiv.org/abs/2612.01375'>Dependency-Complete Tool Discovery for Enterprise AI Agents</a></td><td>28</td><td>0</td><td>AI</td><td>기업 tool 탐색 의존성 완결성, 로봇과 무관함</td></tr>
<tr><td>546</td><td><a href='https://arxiv.org/abs/2612.02056'>Beyond Pointwise: Learning Global Ranking Preferences for Efficient LLM Reranking</a></td><td>28</td><td>0</td><td>NLP</td><td>LLM reranking 전역 선호 학습, 로봇과 무관함</td></tr>
<tr><td>547</td><td><a href='https://arxiv.org/abs/2612.02337'>Benchmarks&#x27; First Exam: 13 Levels of AI Benchmarks</a></td><td>28</td><td>0</td><td>AI</td><td>AI 벤치마크 13단계 분류, 로봇과 무관함</td></tr>
<tr><td>548</td><td><a href='https://arxiv.org/abs/2612.02063'>Synthetic Triangulation Matting for Translucent Color-Key Assets</a></td><td>27</td><td>0</td><td>CV</td><td>반투명 색 키 matting임. 영상 제작용임</td></tr>
<tr><td>549</td><td><a href='https://arxiv.org/abs/2612.02201'>Adapting Foundation Models for Lesion-Aware Retrieval in 3D Neuroimaging</a></td><td>27</td><td>0</td><td>CV</td><td>3D 신경영상 병변 검색용 foundation model 적응임. 의료 특화임</td></tr>
<tr><td>550</td><td><a href='https://arxiv.org/abs/2612.00615'>How Scoring Choices Affect Model Comparisons in Cross-Lingual Legal Document Classification</a></td><td>27</td><td>0</td><td>NLP</td><td>법률 문서 교차언어 분류의 점수 방식 비교, 로봇과 무관함</td></tr>
<tr><td>551</td><td><a href='https://arxiv.org/abs/2612.01116'>CulturaVerse: Culturally-Aware Multilingual Jailbreak Attacks on Large Language Models</a></td><td>27</td><td>0</td><td>NLP</td><td>다문화 jailbreak 공격, 로봇과 무관함</td></tr>
<tr><td>552</td><td><a href='https://arxiv.org/abs/2612.01089'>Human-Centered Evaluation of Large Language Models: Multi-Problem Reasoning, Writing Competence, and Visual Referential Communication</a></td><td>26</td><td>1</td><td>NLP</td><td>LLM 인간중심 평가 학위논문 모음, 로봇과 무관함</td></tr>
<tr><td>553</td><td><a href='https://arxiv.org/abs/2612.01708'>Noise Stability Predicts Which Face Images Are Easy to Attack: A Benchmark of Fragility Estimators Across Face Recognizers</a></td><td>26</td><td>0</td><td>CV</td><td>얼굴 인식 공격 취약성 추정 benchmark임. 로봇과 무관함</td></tr>
<tr><td>554</td><td><a href='https://arxiv.org/abs/2612.01945'>Same Patient, Same Disease: One Anatomy-Aware Embedding for 2D-3D Brain MRI Retrieval</a></td><td>26</td><td>0</td><td>CV</td><td>뇌 MRI 2D-3D 검색 embedding임. 의료 도메인 특화임</td></tr>
<tr><td>555</td><td><a href='https://arxiv.org/abs/2612.00100'>Conditional Projective Scenario Systems for Long-Horizon Joint Forecasting</a></td><td>26</td><td>0</td><td>LG</td><td>시계열 장기 joint forecasting 방법임. 로봇 무관함</td></tr>
<tr><td>556</td><td><a href='https://arxiv.org/abs/2612.00325'>The Price of Exact Shapley Values: Lower Bounds by Interaction Order, Deterministic Rules, and ArraySHAP</a></td><td>26</td><td>0</td><td>LG</td><td>정확한 Shapley 값 계산 하한 이론임. 로봇 무관함</td></tr>
<tr><td>557</td><td><a href='https://arxiv.org/abs/2612.00536'>Nonmember-Law Matching for Suppressing Unlearning Signatures</a></td><td>26</td><td>0</td><td>NLP</td><td>unlearning 흔적 억제임. 로봇 무관함</td></tr>
<tr><td>558</td><td><a href='https://arxiv.org/abs/2612.00586'>Can we skip validation? A cross-family, cost-aware study of generalization measures for model selection</a></td><td>26</td><td>0</td><td>LG</td><td>일반화 측도로 validation 생략이 가능한지 평가함. 로봇 무관함</td></tr>
<tr><td>559</td><td><a href='https://arxiv.org/abs/2612.00622'>Conformal Structure Optimisation under a Matched Guarantee</a></td><td>26</td><td>0</td><td>LG</td><td>conformal 구조 최적화 이론임. 로봇 무관함</td></tr>
<tr><td>560</td><td><a href='https://arxiv.org/abs/2612.00961'>FedNAP: Nuisance-Aware Federated Preference Learning for LLM Alignment</a></td><td>26</td><td>0</td><td>NLP</td><td>federated 선호 학습의 nuisance 보정임. 로봇 무관함</td></tr>
<tr><td>561</td><td><a href='https://arxiv.org/abs/2612.01098'>LaVA: Flexible Machine Unlearning through Learnable Vector Arithmetic</a></td><td>26</td><td>0</td><td>LG</td><td>vector arithmetic 기반 machine unlearning임. 로봇 무관함</td></tr>
<tr><td>562</td><td><a href='https://arxiv.org/abs/2612.01273'>Distributed MoE Pretraining with DiLoCo: Routing Stability Under Infrequent Synchronization</a></td><td>26</td><td>0</td><td>LG</td><td>DiLoCo 분산 MoE pretraining의 routing 안정성임. 시스템 연구임</td></tr>
<tr><td>563</td><td><a href='https://arxiv.org/abs/2612.01547'>Silent Blending in Cross-Paradigm Health Agents: Paradigm-Aware Retrieval for Disclosing Disagreement Across Allopathic, Ayurvedic and Fitness Knowledge</a></td><td>26</td><td>0</td><td>NLP</td><td>건강 지식 패러다임 간 불일치 공개 검색, 로봇과 무관함</td></tr>
<tr><td>564</td><td><a href='https://arxiv.org/abs/2612.01146'>RILLE: Contact-Qualified Simulation of 4,096 Lunar Rover Worlds at 20 Hz</a></td><td>25</td><td>4</td><td>Robotics</td><td>달 탐사 로버용 GPU 시뮬레이터임. 시스템 성능 보고 중심이고 학습 기여 약함</td></tr>
<tr><td>565</td><td><a href='https://arxiv.org/abs/2612.02262'>Robot to Elicit Resilience Reflection for Individuals Living with Cognitive Decline</a></td><td>25</td><td>3</td><td>HRI</td><td>인지 저하 노인용 회복탄력성 대화 로봇임. HRI 시스템 연구이고 학습 기여 약함</td></tr>
<tr><td>566</td><td><a href='https://arxiv.org/abs/2612.01231'>HybridRSC: Compact Gated CNN-Attention Networks for Fine-Grained Road Surface Classification</a></td><td>25</td><td>2</td><td>CV</td><td>도로 표면 분류용 compact CNN으로 incremental임</td></tr>
<tr><td>567</td><td><a href='https://arxiv.org/abs/2612.01321'>AngleDrone: Benchmarking Full-Range Viewpoint Robustness in UAV Optical Object Detection</a></td><td>25</td><td>2</td><td>CV</td><td>UAV 시점별 detection benchmark로 단순 benchmark 기여임</td></tr>
<tr><td>568</td><td><a href='https://arxiv.org/abs/2612.00832'>From Understanding to Recommendation: Benchmarking and Empowering Multimodal Large Language Models for Portrait Photography</a></td><td>25</td><td>1</td><td>Multimodal</td><td>인물사진 구도 추천 benchmark로 로보틱스와 무관함</td></tr>
<tr><td>569</td><td><a href='https://arxiv.org/abs/2612.00855'>CodedHDR: Single-Shot HDR from Coded Frames</a></td><td>25</td><td>1</td><td>CV</td><td>coded RAW 단일 샷 HDR 복원으로 이미징 연구이며 로보틱스와 거리가 멈</td></tr>
<tr><td>570</td><td><a href='https://arxiv.org/abs/2612.01155'>Beyond Feature Space: Semantic-to-Parameter Generation for Zero-Shot Skeleton-based Action Recognition</a></td><td>25</td><td>1</td><td>CV</td><td>skeleton zero-shot 행동인식에 parameter 생성을 쓰나 로보틱스와 거리가 멈</td></tr>
<tr><td>571</td><td><a href='https://arxiv.org/abs/2612.01358'>Interpretable Differentially Private Continual Learning with Prototype-Based Classifiers</a></td><td>25</td><td>1</td><td>LG</td><td>differential privacy 하의 prototype 기반 continual learning임. 분류 benchmark 중심이고 로봇 연결 약함</td></tr>
<tr><td>572</td><td><a href='https://arxiv.org/abs/2612.02038'>ALPS: Annealed Local Penalties for Efficient Sobolev Regularization on Implicit Neural Representations</a></td><td>25</td><td>1</td><td>CV</td><td>INR의 Sobolev 정규화를 국소 분산으로 근사함. 노이즈 이미지 소규모 실험뿐임</td></tr>
<tr><td>573</td><td><a href='https://arxiv.org/abs/2612.02345'>Geodesic Tensor Diffusion for Estimation of the Local Riemannian Metric in Machine Learning</a></td><td>25</td><td>1</td><td>LG</td><td>데이터 manifold의 국소 Riemannian metric 추정 알고리즘임. 로봇과 거리 있음</td></tr>
<tr><td>574</td><td><a href='https://arxiv.org/abs/2612.00052'>Which Floods Should We Label? Environment-Aware Event Selection for Data-Efficient Flood Mapping</a></td><td>25</td><td>0</td><td>CV</td><td>홍수 매핑 라벨링 대상 선택 문제로 로보틱스와 무관하고 workshop 수준임</td></tr>
<tr><td>575</td><td><a href='https://arxiv.org/abs/2612.00848'>FusionArbiter: Evidence-Constrained Agentic Reasoning for Reliable Remote Sensing Image Fusion</a></td><td>25</td><td>0</td><td>CV</td><td>원격탐사 융합 실험용 agent 프레임워크로 로보틱스와 무관함</td></tr>
<tr><td>576</td><td><a href='https://arxiv.org/abs/2612.01001'>UniMedMICS: Generalizing Training-free Universal Multimodal In-Context 3D Medical Image Segmentation</a></td><td>25</td><td>0</td><td>CV</td><td>3D 의료영상 in-context 분할 파이프라인으로 로보틱스와 무관함</td></tr>
<tr><td>577</td><td><a href='https://arxiv.org/abs/2612.01062'>PNRG: Black-Box Backdoor Detection for Text-to-Image Diffusion Models via Prompt-Null Reconstruction Gap</a></td><td>25</td><td>0</td><td>Generative</td><td>T2I diffusion backdoor 탐지로 로보틱스와 무관함</td></tr>
<tr><td>578</td><td><a href='https://arxiv.org/abs/2612.01466'>ScaleSR: Tiling-Free 4K Super-Resolution via Scale-Aligned One-Step Pixel Diffusion</a></td><td>25</td><td>0</td><td>Generative</td><td>4K super-resolution용 diffusion 구조 개선으로 로보틱스와 무관함</td></tr>
<tr><td>579</td><td><a href='https://arxiv.org/abs/2612.01865'>Exploiting Cross-Modal Coherence Shortcuts: Adversarial Attacks on Audio-Visual Deepfake Detection</a></td><td>25</td><td>0</td><td>Multimodal</td><td>audio-visual deepfake 탐지기 적대 공격임. 로봇과 무관함</td></tr>
<tr><td>580</td><td><a href='https://arxiv.org/abs/2612.02117'>CalliCanvas: Geometry-Constrained Full-Page Chinese Calligraphy Generation from Visual References</a></td><td>25</td><td>0</td><td>Generative</td><td>중국 서예 페이지 생성임. 로봇 무관함</td></tr>
<tr><td>581</td><td><a href='https://arxiv.org/abs/2612.00085'>Skill Scores Tailored to Application-Specific Preferences</a></td><td>25</td><td>0</td><td>LG</td><td>응용별 선호에 맞춘 skill score 평가 방법론임. 로봇 무관함</td></tr>
<tr><td>582</td><td><a href='https://arxiv.org/abs/2612.01289'>Sharp worst-case Kurdyka--Łojasiewicz exponents for deep matrix factorization</a></td><td>25</td><td>0</td><td>LG</td><td>deep matrix factorization KL exponent 이론임. 로봇 무관함</td></tr>
<tr><td>583</td><td><a href='https://arxiv.org/abs/2612.01722'>Laying Off Experts: Domain-Conditioned Pruning of Mixture-of-Experts Models</a></td><td>25</td><td>0</td><td>NLP</td><td>MoE 전문가를 도메인별로 가지치기함. 분석 중심이고 로봇과 무관함</td></tr>
<tr><td>584</td><td><a href='https://arxiv.org/abs/2612.01889'>Response-aware trigger injection for MLLM copyright tracking</a></td><td>25</td><td>0</td><td>Multimodal</td><td>MLLM 저작권 추적용 trigger 주입임. 보안 주제이고 로봇과 무관함</td></tr>
<tr><td>585</td><td><a href='https://arxiv.org/abs/2612.02055'>Looking Back to Forget: Self-Anchored Unlearning Along the Generation Trajectory of Diffusion Language Models</a></td><td>25</td><td>0</td><td>NLP</td><td>diffusion LLM의 unlearning 기법임. 로봇과 무관함</td></tr>
<tr><td>586</td><td><a href='https://arxiv.org/abs/2612.02140'>Benchmarking Graph Self-Supervised Learning for Node-Level Tasks: Insights and a Strong Baseline</a></td><td>25</td><td>0</td><td>LG</td><td>graph SSL benchmark 재평가와 단순 baseline 제안임. 로봇과 무관함</td></tr>
<tr><td>587</td><td><a href='https://arxiv.org/abs/2612.02222'>Tabular Selective Attention</a></td><td>25</td><td>0</td><td>LG</td><td>tabular foundation model의 context 선택 attention임. 로봇과 무관함</td></tr>
<tr><td>588</td><td><a href='https://arxiv.org/abs/2612.02238'>Robust LLM-based User Simulation With Trained Latent-State Dynamics</a></td><td>25</td><td>0</td><td>NLP</td><td>LLM 사용자 시뮬레이터의 latent state 학습임. 로봇과 무관함</td></tr>
<tr><td>589</td><td><a href='https://arxiv.org/abs/2612.00912'>Detecting deletion, insertion, and substitution errors with lattice-based multiple tokenisation confidence estimation</a></td><td>25</td><td>0</td><td>NLP</td><td>음성 인식 confidence 추정, 로봇과 무관함</td></tr>
<tr><td>590</td><td><a href='https://arxiv.org/abs/2612.02017'>Grounding and Source Dependence: Complementary Alignment Scoring for S2ST Data Filtering</a></td><td>25</td><td>0</td><td>NLP</td><td>S2ST 데이터 필터링 정렬 점수, 로봇과 무관함</td></tr>
<tr><td>591</td><td><a href='https://arxiv.org/abs/2612.00239'>Improved Wire Lower Bounds for Constant-Depth Threshold Circuits Computing Parity</a></td><td>25</td><td>0</td><td>AI</td><td>threshold circuit 하한 이론, 로봇과 무관함</td></tr>
<tr><td>592</td><td><a href='https://arxiv.org/abs/2612.00445'>One Encoder, Many Nuances: Adding On-Device Text Classification Tasks in Closed Form</a></td><td>25</td><td>0</td><td>NLP</td><td>온디바이스 분류기 closed form 추가, 로봇과 무관함</td></tr>
<tr><td>593</td><td><a href='https://arxiv.org/abs/2612.00503'>Fact-Checking Evaluation Must be Ambiguity-Aware</a></td><td>25</td><td>0</td><td>NLP</td><td>모호성 인지 fact-checking 평가 position 논문임</td></tr>
<tr><td>594</td><td><a href='https://arxiv.org/abs/2612.00605'>When the Question Changes the Grade: A Paired Benchmark and an Empirical Audit of Mathematical Answer Verifiers</a></td><td>25</td><td>0</td><td>NLP</td><td>수학 답 verifier 감사, 로봇과 무관함</td></tr>
<tr><td>595</td><td><a href='https://arxiv.org/abs/2612.00684'>Alignment Is Not Usefulness: Aspect-Centered Evidence Reasoning for Multimodal Aspect-Based Sentiment Analysis</a></td><td>25</td><td>0</td><td>Multimodal</td><td>멀티모달 감성 분석 증거 추론, 로봇과 무관함</td></tr>
<tr><td>596</td><td><a href='https://arxiv.org/abs/2612.00752'>Complexity as Change Cost: A Unified Software Complexity Model and the Solvability Boundary of AI Coding Agents</a></td><td>25</td><td>0</td><td>AI</td><td>소프트웨어 복잡도 모델, 로봇과 무관함</td></tr>
<tr><td>597</td><td><a href='https://arxiv.org/abs/2612.00909'>Evaluating KV-Cache Eviction Policies for LLM Agents: The Effect on the Shared System Prompt</a></td><td>25</td><td>0</td><td>NLP</td><td>KV cache eviction 정책 평가, 로봇과 무관함</td></tr>
<tr><td>598</td><td><a href='https://arxiv.org/abs/2612.01182'>Evaluating Jev-Style Decision Models Against LLM Judges for Data Selection</a></td><td>25</td><td>0</td><td>LG</td><td>Jev 모델 대 LLM judge 비교, 로봇과 무관함</td></tr>
<tr><td>599</td><td><a href='https://arxiv.org/abs/2612.01196'>VishingArena: Evaluating Role-Dependent Safety of AI Agents under Social-Engineering Attacks</a></td><td>25</td><td>0</td><td>NLP</td><td>vishing 안전성 평가 아레나, 로봇과 무관함</td></tr>
<tr><td>600</td><td><a href='https://arxiv.org/abs/2612.01400'>Time-Consistent Evidence Assembly for AI Agents</a></td><td>25</td><td>0</td><td>AI</td><td>agent 증거 시간 정합 조립, 로봇과 무관함</td></tr>
<tr><td>601</td><td><a href='https://arxiv.org/abs/2612.01442'>ODySE: Evidence-Selected Minority-Aware Ranking for Pluralistic Preferences</a></td><td>25</td><td>0</td><td>LG</td><td>소수 선호 순위 학습, 로봇과 무관함</td></tr>
<tr><td>602</td><td><a href='https://arxiv.org/abs/2612.01703'>From Words to Hues: How LLM Representations Align with Human Colour-Naming Geometry</a></td><td>25</td><td>0</td><td>NLP</td><td>LLM 색 이름 geometry 정렬, 로봇과 무관함</td></tr>
<tr><td>603</td><td><a href='https://arxiv.org/abs/2612.02011'>Where Modal Logic Meets Machine Learning: Graph Neural Networks</a></td><td>25</td><td>0</td><td>LG</td><td>modal logic과 GNN 서베이, 로봇과 무관함</td></tr>
<tr><td>604</td><td><a href='https://arxiv.org/abs/2612.02240'>The Harm Audits Can&#x27;t See: How Reward-Model Bias Reaches Users</a></td><td>25</td><td>0</td><td>LG</td><td>reward model 편향 감사, 로봇과 무관함</td></tr>
<tr><td>605</td><td><a href='https://arxiv.org/abs/2612.02431'>EvalOpt: Evolving Evaluators for Open-Ended Tasks with Human Feedback</a></td><td>25</td><td>0</td><td>NLP</td><td>open-ended evaluator 진화, 로봇과 무관함</td></tr>
<tr><td>606</td><td><a href='https://arxiv.org/abs/2612.02203'>Deep Learning Transfer and Multimodal Evidence for Sonar UXO Classification</a></td><td>24</td><td>1</td><td>CV</td><td>소나 UXO 분류 transfer 연구임. 도메인 특화임</td></tr>
<tr><td>607</td><td><a href='https://arxiv.org/abs/2612.00374'>Beyond Uniform Delays: Structured Memory for Nonlinear Vector Autoregressive Forecasting</a></td><td>24</td><td>1</td><td>LG</td><td>NVAR 예측용 구조적 delay memory임. 시계열 도메인임</td></tr>
<tr><td>608</td><td><a href='https://arxiv.org/abs/2612.02073'>VesselGDA: Hierarchical Structural Adaptation with Graph-Based Topology Reasoning for Source-Free Cross-Domain Vessel Segmentation</a></td><td>24</td><td>0</td><td>CV</td><td>혈관 분할 source-free domain adaptation임. 의료 특화임</td></tr>
<tr><td>609</td><td><a href='https://arxiv.org/abs/2612.02224'>Evaluating and Improving Concept Prediction Models for Histopathological Discovery</a></td><td>24</td><td>0</td><td>CV</td><td>병리 concept 예측 모델 평가임. 의료 특화임</td></tr>
<tr><td>610</td><td><a href='https://arxiv.org/abs/2612.00007'>Evaluating Mars 2.0 Across Past and Present Climates: Interpolation, Extrapolation, and Reanalysis</a></td><td>24</td><td>0</td><td>LG</td><td>화성 대기 emulator 평가임. 도메인 특화임</td></tr>
<tr><td>611</td><td><a href='https://arxiv.org/abs/2612.00074'>Polaris-Mist: Enterprise Semantic Redaction via Unmasked Bidirectional LLMs and Punctuation-Isolated CRFs</a></td><td>24</td><td>0</td><td>NLP</td><td>기업 문서 redaction용 LLM과 CRF임. 로봇 무관함</td></tr>
<tr><td>612</td><td><a href='https://arxiv.org/abs/2612.00256'>Graph-Aware Token Coarsening for Efficient Transformer-Based Wireless Foundation Models</a></td><td>24</td><td>0</td><td>LG</td><td>무선 foundation model token 축소임. 통신 도메인임</td></tr>
<tr><td>613</td><td><a href='https://arxiv.org/abs/2612.00508'>BatchMax Sampling for Low-rank Factorization</a></td><td>24</td><td>0</td><td>LG</td><td>column subset selection 샘플링 이론임. 로봇 무관함</td></tr>
<tr><td>614</td><td><a href='https://arxiv.org/abs/2612.00583'>Data-dependency profiles of learning algorithms and two ways to forget your training set</a></td><td>24</td><td>0</td><td>LG</td><td>학습 알고리즘 데이터 의존성 이론임. 로봇 무관함</td></tr>
<tr><td>615</td><td><a href='https://arxiv.org/abs/2612.00675'>Convolutional Dynamic Rotary Positional Encoding</a></td><td>24</td><td>0</td><td>NLP</td><td>ASR용 convolutional dynamic RoPE임. 로봇 무관함</td></tr>
<tr><td>616</td><td><a href='https://arxiv.org/abs/2612.00905'>pcpbench: A Benchmark for Per-Class Conformal Coverage under Distribution Shift</a></td><td>24</td><td>0</td><td>LG</td><td>class별 conformal coverage benchmark임. 로봇 무관함</td></tr>
<tr><td>617</td><td><a href='https://arxiv.org/abs/2612.01009'>Direct, Proxy, or Joint? Tracing Compression-Induced Fairness Drift in LLMs with Harsanyi Interactions</a></td><td>24</td><td>0</td><td>NLP</td><td>LLM 압축에 따른 fairness drift 분석임. 로봇 무관함</td></tr>
<tr><td>618</td><td><a href='https://arxiv.org/abs/2612.01189'>FedReCall: Recalling Client-Specific Directions in Federated LoRA Fine-tuning</a></td><td>24</td><td>0</td><td>LG</td><td>federated LoRA에서 client별 방향 복원임. 로봇 무관함</td></tr>
<tr><td>619</td><td><a href='https://arxiv.org/abs/2612.01303'>Verified Numerics from Natural Language: Teaching a Small Language Model to Write Groundwater-Flow Solvers</a></td><td>24</td><td>0</td><td>NLP</td><td>소형 LM이 지하수 solver 코드를 검증 가능하게 작성함. 로봇 무관함</td></tr>
<tr><td>620</td><td><a href='https://arxiv.org/abs/2612.01316'>Spectral Control for LatentMoE</a></td><td>24</td><td>0</td><td>LG</td><td>LatentMoE의 spectral control임. 로봇 무관함</td></tr>
<tr><td>621</td><td><a href='https://arxiv.org/abs/2612.00941'>From Enterprise Pipelines to Agent Context: Distilling Compact Models for Schema Lineage</a></td><td>24</td><td>0</td><td>NLP</td><td>기업 데이터 스키마 lineage용 compact 모델, 로봇과 무관함</td></tr>
<tr><td>622</td><td><a href='https://arxiv.org/abs/2612.01747'>Sublanguage Alignment: A Linguistically-Grounded Evluation Method for Domain-Specific Text Generation</a></td><td>24</td><td>0</td><td>NLP</td><td>도메인 텍스트 생성 평가법, 로봇과 무관함</td></tr>
<tr><td>623</td><td><a href='https://arxiv.org/abs/2612.00691'>From Sim to Real and Back: A Physics Simulator for FIRST Tech Challenge</a></td><td>22</td><td>4</td><td>Robotics</td><td>FIRST Tech Challenge용 시뮬레이터임. call 비용이 추정치이고 실기 비교가 아직 없음</td></tr>
<tr><td>624</td><td><a href='https://arxiv.org/abs/2612.01240'>Design Optimization of Fixed-Configuration Fully Actuated Multirotors</a></td><td>22</td><td>4</td><td>Robotics</td><td>fully actuated multirotor 설계 최적화 비교 연구임. 학습과 무관한 기구 설계임</td></tr>
<tr><td>625</td><td><a href='https://arxiv.org/abs/2612.01340'>A Physics-Informed EKF with Cross-Covariance Awareness for Underwater Navigation</a></td><td>22</td><td>4</td><td>Robotics</td><td>수중 항법용 cross-covariance EKF임. 필터 개선이고 학습 기여 약함</td></tr>
<tr><td>626</td><td><a href='https://arxiv.org/abs/2612.02379'>Image Robotic Auto-photographing System for Remote Visual Train Bogie Inspection: A Multi-Environment Gaze-Speed and 3D Clustering Approach</a></td><td>22</td><td>4</td><td>Robotics</td><td>열차 대차 점검 로봇 촬영 시스템임. 2025 학회 논문이고 응용 특화임</td></tr>
<tr><td>627</td><td><a href='https://arxiv.org/abs/2612.00879'>PARSEC: An Agentic Harness for Air Traffic Control</a></td><td>22</td><td>3</td><td>RL</td><td>항공 교통 관제용 safe RL harness임. 대회 기술 보고서이고 seed 하나 결과임</td></tr>
<tr><td>628</td><td><a href='https://arxiv.org/abs/2612.00987'>Camera-Free Lane Determination and Carrier-Phase Lane Tracking on Smartphones</a></td><td>22</td><td>2</td><td>Navigation</td><td>스마트폰 GNSS 기반 차선 판정 benchmark로 응용 특화임</td></tr>
<tr><td>629</td><td><a href='https://arxiv.org/abs/2612.01372'>Accurate and robust 3D reconstruction of wind turbine blade leading edges from high-resolution images</a></td><td>22</td><td>2</td><td>3D Vision</td><td>풍력 블레이드 3D 복원 응용으로 특정 도메인 중심임</td></tr>
<tr><td>630</td><td><a href='https://arxiv.org/abs/2612.01388'>Segmentation and quantification of surface defects in 3D reconstructions for damage assessment and inspection</a></td><td>22</td><td>2</td><td>3D Vision</td><td>3D 복원에서 spline fitting으로 표면 결함을 분할하는 inspection 응용임</td></tr>
<tr><td>631</td><td><a href='https://arxiv.org/abs/2612.00626'>Seeing Hurricane Damage Before It Happens: Multimodal GeoAI for Street-Level Prediction and Visualization</a></td><td>22</td><td>1</td><td>Multimodal</td><td>허리케인 피해 예측 GeoAI로 로보틱스와 무관함</td></tr>
<tr><td>632</td><td><a href='https://arxiv.org/abs/2612.00745'>Individual-plant snap bean yield estimation from smartphone RGB images under agrivoltaic shading using canopy traits and frozen DINOv2 embeddings</a></td><td>22</td><td>1</td><td>CV</td><td>스마트폰 영상 기반 작물 수확량 추정으로 로보틱스와 거리가 멈</td></tr>
<tr><td>633</td><td><a href='https://arxiv.org/abs/2612.01068'>GoldToken: Routine-Level Assessment and Gold-Exemplar Retrieval in Trampoline Gymnastics</a></td><td>22</td><td>1</td><td>Video</td><td>트램폴린 동작 품질 평가이며 저자도 유의미한 이득이 없음을 보고함</td></tr>
<tr><td>634</td><td><a href='https://arxiv.org/abs/2612.02324'>Physical Robustness under Equation Corruption</a></td><td>22</td><td>1</td><td>LG</td><td>PDE surrogate의 물리 robustness를 반응 정합으로 평가함. 로봇과 무관함</td></tr>
<tr><td>635</td><td><a href='https://arxiv.org/abs/2612.00189'>SCoPE: Leveraging Search and Confirmatory Patterns in Eye-Gaze Improves Gaze-Guided Medical Image Analysis</a></td><td>22</td><td>0</td><td>CV</td><td>의료영상 시선 예측으로 로보틱스와 무관함</td></tr>
<tr><td>636</td><td><a href='https://arxiv.org/abs/2612.00213'>Composite Stability of Graph ConvNets</a></td><td>22</td><td>0</td><td>CV</td><td>skeleton 행동인식용 active learning으로 로보틱스와 거리가 멀고 기여가 협소함</td></tr>
<tr><td>637</td><td><a href='https://arxiv.org/abs/2612.00288'>ULTRA: A Unified Lifted Transformer for 3D CT Vision-Language Pretraining with 2D X-rays</a></td><td>22</td><td>0</td><td>Multimodal</td><td>CT 영상-언어 사전학습으로 로보틱스와 무관함</td></tr>
<tr><td>638</td><td><a href='https://arxiv.org/abs/2612.00313'>Detecting Prescribed Fire with AlphaEarth Foundations Embeddings</a></td><td>22</td><td>0</td><td>CV</td><td>위성 embedding 기반 prescribed fire 탐지로 로보틱스와 무관함</td></tr>
<tr><td>639</td><td><a href='https://arxiv.org/abs/2612.00468'>$HTP$: Hessian Tube Priors on Neural SDFs for Sparse Vessel Reconstruction</a></td><td>22</td><td>0</td><td>3D Vision</td><td>혈관 neural SDF 정칙화로 의료 3D 재구성에 한정됨</td></tr>
<tr><td>640</td><td><a href='https://arxiv.org/abs/2612.00671'>Breaking Data Bottlenecks in Hyperspectral Remote Sensing: The OFA-HSI Dataset</a></td><td>22</td><td>0</td><td>CV</td><td>hyperspectral 원격탐사 데이터셋으로 로보틱스와 무관함</td></tr>
<tr><td>641</td><td><a href='https://arxiv.org/abs/2612.00689'>HELIOS: Hyperbolic Generalized Category Discovery for Remote Sensing</a></td><td>22</td><td>0</td><td>CV</td><td>원격탐사 GCD에 hyperbolic 임베딩을 쓰는 방법으로 로보틱스와 무관함</td></tr>
<tr><td>642</td><td><a href='https://arxiv.org/abs/2612.00803'>Interpretable Remote Sensing Image Classification with Limited Labels Based on Active Learning of Deep Belief Rules</a></td><td>22</td><td>0</td><td>CV</td><td>원격탐사 분류용 belief rule과 active learning으로 로보틱스와 무관함</td></tr>
<tr><td>643</td><td><a href='https://arxiv.org/abs/2612.00878'>ApexHDR: Alternating-Pattern Exposure HDR Video Reconstruction via Cross-Exposure Guided Interpolation and Denoising</a></td><td>22</td><td>0</td><td>CV</td><td>교번 노출 HDR 비디오 복원의 incremental 개선임</td></tr>
<tr><td>644</td><td><a href='https://arxiv.org/abs/2612.01167'>Beyond Beat Alignment: Measuring and Improving Music-Motion Coupling in 3D Dance Generation</a></td><td>22</td><td>0</td><td>Generative</td><td>음악 기반 3D 춤 생성의 정렬 지표 개선으로 로보틱스와 무관함</td></tr>
<tr><td>645</td><td><a href='https://arxiv.org/abs/2612.01552'>SF-DST: Adapting Vision-Language Models for Anomaly Detection via Asymmetric Modulation and A-LoRA</a></td><td>22</td><td>0</td><td>CV</td><td>VLM 산업 이상탐지 adapter 설계로 로보틱스와 무관함</td></tr>
<tr><td>646</td><td><a href='https://arxiv.org/abs/2612.01604'>From Similarity to Evidence: Image Copy Detection by Predicting Transformation Sequences</a></td><td>22</td><td>0</td><td>CV</td><td>이미지 복제 탐지를 변환 순서 예측으로 바꾸는 문제로 로보틱스와 무관함</td></tr>
<tr><td>647</td><td><a href='https://arxiv.org/abs/2612.01644'>Manufactured Matches: Generative Face Restoration Inflates False Alarms in Open-Set Low-Resolution Recognition</a></td><td>22</td><td>0</td><td>CV</td><td>생성 얼굴 복원이 오탐을 늘린다는 분석으로 로보틱스와 무관함</td></tr>
<tr><td>648</td><td><a href='https://arxiv.org/abs/2612.01983'>Self-Supervised Network-Guided Physical Candidate Inference for Reduced-Band LWIR Material Identification and Texture Recovery</a></td><td>22</td><td>0</td><td>CV</td><td>LWIR 초분광 물질 식별임. 로봇과 무관함</td></tr>
<tr><td>649</td><td><a href='https://arxiv.org/abs/2612.02171'>Level-Set-Guided CNN-Based Segmentation of CTPA Scans for Pulmonary Emboli Extraction</a></td><td>22</td><td>0</td><td>CV</td><td>CTPA 폐색전 분할임. 의료 특화임</td></tr>
<tr><td>650</td><td><a href='https://arxiv.org/abs/2612.00005'>SURMA-Flow: A Deep Learning Rectified-Flow Rainfall Prior with Gauge and Satellite Guidance for 5-km Daily Analysis over Bangladesh</a></td><td>22</td><td>0</td><td>LG</td><td>방글라데시 강수 rectified-flow prior임. 기상 도메인임</td></tr>
<tr><td>651</td><td><a href='https://arxiv.org/abs/2612.00036'>PatientSpace: A multimodal graph-based latent representation framework for modeling neurodegenerative disease heterogeneity</a></td><td>22</td><td>0</td><td>LG</td><td>신경퇴행 질환 이질성 표현 framework임. 의료 특화임</td></tr>
<tr><td>652</td><td><a href='https://arxiv.org/abs/2612.00201'>Spatiotemporal Learning of Microstructure Evolution in Coupled Phase-Field Systems from Partial Physical State Observations</a></td><td>22</td><td>0</td><td>LG</td><td>phase-field 미세구조 예측임. 재료과학 도메인임</td></tr>
<tr><td>653</td><td><a href='https://arxiv.org/abs/2612.00334'>EnergyCast: Forecasting with Random Cut Forests</a></td><td>22</td><td>0</td><td>LG</td><td>Random Cut Forest 에너지 예측임. 도메인 특화임</td></tr>
<tr><td>654</td><td><a href='https://arxiv.org/abs/2612.00430'>When Does Learning Improve Heuristic Pricing for Graph Coloring? From Static to Dynamic Vertex Scoring</a></td><td>22</td><td>0</td><td>LG</td><td>graph coloring pricing heuristic 학습 분석임. 조합 최적화 도메인임</td></tr>
<tr><td>655</td><td><a href='https://arxiv.org/abs/2612.00454'>ChemSteer: Controllable Molecular Generation via Locally Linear Steering in Chemical Language Models</a></td><td>22</td><td>0</td><td>LG</td><td>화학 언어 모델 steering임. 분자 생성 도메인임</td></tr>
<tr><td>656</td><td><a href='https://arxiv.org/abs/2612.00494'>LeanExplore Bench: A Benchmark for Lean 4 Declaration Search</a></td><td>22</td><td>0</td><td>NLP</td><td>Lean 4 declaration 검색 benchmark임. 로봇 무관함</td></tr>
<tr><td>657</td><td><a href='https://arxiv.org/abs/2612.00511'>StruggleTab: A Challenging Benchmark for Tabular Synthesis Models</a></td><td>22</td><td>0</td><td>LG</td><td>표 합성 모델 benchmark임. 로봇 무관함</td></tr>
<tr><td>658</td><td><a href='https://arxiv.org/abs/2612.00543'>Revisiting Out-of-Distribution Molecular Property Prediction: Competitive Simple Models and the Importance of Evaluation Design</a></td><td>22</td><td>0</td><td>LG</td><td>분자 OOD 예측 benchmark 재현 연구임. 로봇 무관함</td></tr>
<tr><td>659</td><td><a href='https://arxiv.org/abs/2612.00821'>QDMAC: Query-Distribution Mask-Aligned Context for TabPFN</a></td><td>22</td><td>0</td><td>LG</td><td>TabPFN 결측 mask 정렬임. 로봇 무관함</td></tr>
<tr><td>660</td><td><a href='https://arxiv.org/abs/2612.00890'>TimeCanary: Randomized Training Data Attribution for Time Series Foundation Models</a></td><td>22</td><td>0</td><td>LG</td><td>시계열 foundation model 데이터 귀속임. 로봇 무관함</td></tr>
<tr><td>661</td><td><a href='https://arxiv.org/abs/2612.00900'>A Learnable Interpolant Flow Sampling Method for Physics-Informed Neural Networks</a></td><td>22</td><td>0</td><td>LG</td><td>PINN collocation 샘플링 방법임. 로봇 무관함</td></tr>
<tr><td>662</td><td><a href='https://arxiv.org/abs/2612.00913'>Retail Merchandise Planning using Reinforcement Learning</a></td><td>22</td><td>0</td><td>RL</td><td>소매 상품 계획 RL임. 로봇 무관함</td></tr>
<tr><td>663</td><td><a href='https://arxiv.org/abs/2612.01002'>Boundary-Diverting Unlearnable Examples against Linear Probing</a></td><td>22</td><td>0</td><td>LG</td><td>linear probing 대상 unlearnable example임. 로봇 무관함</td></tr>
<tr><td>664</td><td><a href='https://arxiv.org/abs/2612.01168'>Neural Engineering with Weight-Space Programming: Efficient Tabular Predictors Built by LLMs</a></td><td>22</td><td>0</td><td>LG</td><td>LLM이 만든 효율적 tabular predictor임. 로봇 무관함</td></tr>
<tr><td>665</td><td><a href='https://arxiv.org/abs/2612.01595'>On the interaction of knowledge distillation and network growth</a></td><td>22</td><td>0</td><td>LG</td><td>network growth와 distillation의 상호작용 분석임. CIFAR-100 소규모 실험뿐임</td></tr>
<tr><td>666</td><td><a href='https://arxiv.org/abs/2612.01685'>FIMOSS: Fair In-Context Learning via Multi-Objective Subset Selection</a></td><td>22</td><td>0</td><td>NLP</td><td>ICL 예시 부분집합 선택으로 공정성을 높임. 텍스트 분류 한정이고 로봇과 무관함</td></tr>
<tr><td>667</td><td><a href='https://arxiv.org/abs/2612.02184'>Ultra-weak separable physics-informed neural networks</a></td><td>22</td><td>0</td><td>LG</td><td>PDE용 ultra-weak separable PINN임. 로봇과 무관함</td></tr>
<tr><td>668</td><td><a href='https://arxiv.org/abs/2612.02304'>Alignment and Convergence Analyses of Gradient Flow in Two-Layer Convolutional Neural Networks</a></td><td>22</td><td>0</td><td>LG</td><td>2층 CNN gradient flow 정렬 분석임. 로봇과 무관함</td></tr>
<tr><td>669</td><td><a href='https://arxiv.org/abs/2612.02334'>The Cross-Entropy Gap: Scaling Laws for Sign Descent and Gradient Descent</a></td><td>22</td><td>0</td><td>LG</td><td>sign descent와 GD의 scaling law 이론임. 로봇과 무관함</td></tr>
<tr><td>670</td><td><a href='https://arxiv.org/abs/2612.02419'>TextPredOpt: A Testbed for LLM Predict-then-Optimize with Textual Information</a></td><td>22</td><td>0</td><td>NLP</td><td>텍스트 기반 predict-then-optimize testbed임. 로봇과 무관함</td></tr>
<tr><td>671</td><td><a href='https://arxiv.org/abs/2612.01575'>Xing-Audio4.0-ASR Technical Report</a></td><td>22</td><td>0</td><td>NLP</td><td>ASR 기술 보고서, 로봇과 무관함</td></tr>
<tr><td>672</td><td><a href='https://arxiv.org/abs/2612.01877'>The Temporal-Semantic Graph: Topological Modeling of Narrative Evolution in Political Discourse</a></td><td>22</td><td>0</td><td>NLP</td><td>정치 담론 위상 그래프 모델, 로봇과 무관함</td></tr>
<tr><td>673</td><td><a href='https://arxiv.org/abs/2612.02114'>Tiny Malaysian Speech-to-Text</a></td><td>22</td><td>0</td><td>NLP</td><td>말레이 ASR 소형 모델, 로봇과 무관함</td></tr>
<tr><td>674</td><td><a href='https://arxiv.org/abs/2612.02306'>FairSummEval: Unified Evaluator for Fairness in Abstractive Multi-document Summarization</a></td><td>22</td><td>0</td><td>NLP</td><td>요약 공정성 평가기, 로봇과 무관함</td></tr>
<tr><td>675</td><td><a href='https://arxiv.org/abs/2612.00616'>Where the Language Gap Hides: False Blocks, Misses and Review Load of a Multilingual Input Guard on Naturally Authored Requests</a></td><td>22</td><td>0</td><td>NLP</td><td>다국어 입력 guard 오차 분석, 로봇과 무관함</td></tr>
<tr><td>676</td><td><a href='https://arxiv.org/abs/2612.00972'>Who Gets Cited? A Game-Theoretic Approach to Generative Engine Optimization</a></td><td>22</td><td>0</td><td>AI</td><td>generative engine optimization 게임이론, 로봇과 무관함</td></tr>
<tr><td>677</td><td><a href='https://arxiv.org/abs/2612.01102'>Learning Depression Interviewing through Virtual Patient Interaction</a></td><td>22</td><td>0</td><td>NLP</td><td>우울 면담 가상 환자 학습, 로봇과 무관함</td></tr>
<tr><td>678</td><td><a href='https://arxiv.org/abs/2612.01275'>MobSys1-Bench: Benchmarking Decision Models for Next-Location Prediction</a></td><td>22</td><td>0</td><td>LG</td><td>다음 위치 예측 벤치마크, 로봇과 무관함</td></tr>
<tr><td>679</td><td><a href='https://arxiv.org/abs/2612.01545'>A Situational Context Model for Context-aware Prediction</a></td><td>22</td><td>0</td><td>LG</td><td>일상 situational context 모델, 로봇과 무관함</td></tr>
<tr><td>680</td><td><a href='https://arxiv.org/abs/2612.01737'>One Forecast, One World: Adaptive Evidence Reasoning for Context-Aware Time Series Forecasting</a></td><td>22</td><td>0</td><td>LG</td><td>context-aware 시계열 예측, 로봇과 무관함</td></tr>
<tr><td>681</td><td><a href='https://arxiv.org/abs/2612.01744'>DecoTrace: Reducing Topology Traces in LLM Multi-Agent Systems</a></td><td>22</td><td>0</td><td>NLP</td><td>multi-agent topology trace 감소, 로봇과 무관함</td></tr>
<tr><td>682</td><td><a href='https://arxiv.org/abs/2612.01979'>How to Guide Relation-Free Graphs? Coverage-Aware Graph Retrieval-Augmented Generation via Syntax-Constrained Propagation</a></td><td>22</td><td>0</td><td>NLP</td><td>graph RAG coverage 전파, 로봇과 무관함</td></tr>
<tr><td>683</td><td><a href='https://arxiv.org/abs/2612.02296'>SwayBench: A Two-Way Benchmark for Sycophancy Across Multi-Turn Conversations</a></td><td>22</td><td>0</td><td>NLP</td><td>sycophancy 양방향 벤치마크, 로봇과 무관함</td></tr>
<tr><td>684</td><td><a href='https://arxiv.org/abs/2612.01743'>Artificial Personality for robots and agents: Behaviora</a></td><td>20</td><td>3</td><td>Embodied AI</td><td>인공 성격 구현 아키텍처임. 그림 그리기 시연뿐이고 정량 평가가 없음</td></tr>
<tr><td>685</td><td><a href='https://arxiv.org/abs/2612.00898'>Uncertainty-Aware Modality Fusion for Unaligned RGB-T Salient Object Detection</a></td><td>20</td><td>1</td><td>CV</td><td>비정렬 RGB-T 두드러진 객체 탐지 module 설계로 incremental임</td></tr>
<tr><td>686</td><td><a href='https://arxiv.org/abs/2612.01763'>A Multi-Modal Approach to 3D Shape Classification: Fusing PointNet and Multi-View Convolutional Neural Networks</a></td><td>20</td><td>1</td><td>3D Vision</td><td>PointNet과 MVCNN 융합 3D 형상 분류임. 새로움 낮고 구식 설정임</td></tr>
<tr><td>687</td><td><a href='https://arxiv.org/abs/2612.01695'>TrajRoformer: Learning-based Sparse Trajectory Recovery without Dense Training Data</a></td><td>20</td><td>1</td><td>LG</td><td>GPS 궤적 복원 모델임. 교통 응용이고 로봇 연결 약함</td></tr>
<tr><td>688</td><td><a href='https://arxiv.org/abs/2612.00408'>Learning to localize and verify CT findings from radiology reports</a></td><td>20</td><td>0</td><td>Multimodal</td><td>흉부 CT 소견 위치 추정으로 로보틱스와 무관함</td></tr>
<tr><td>689</td><td><a href='https://arxiv.org/abs/2612.00225'>HERON: Electrocardiogram Reconstruction from Photoplethysmography with Multimodal Conditioning</a></td><td>20</td><td>0</td><td>LG</td><td>PPG에서 ECG 복원임. 의료 신호 도메인임</td></tr>
<tr><td>690</td><td><a href='https://arxiv.org/abs/2612.00272'>Neural Tensor Tomography: implicit neural fields for X-ray scattering of nanostructured materials</a></td><td>20</td><td>0</td><td>LG</td><td>X선 산란 tensor tomography용 neural field임. 재료과학 도메인임</td></tr>
<tr><td>691</td><td><a href='https://arxiv.org/abs/2612.00328'>HydroFM: Toward a Hydrological Foundation Model through Process-Informed Adaptation</a></td><td>20</td><td>0</td><td>LG</td><td>수문 foundation model임. 도메인 특화임</td></tr>
<tr><td>692</td><td><a href='https://arxiv.org/abs/2612.00540'>Predicting LLM Benchmark Performance from Few Labels: LLM-Rated Item Difficulty and Hierarchical Shrinkage for Cold-Start Evaluation</a></td><td>20</td><td>0</td><td>LG</td><td>LLM benchmark 정답 확률 예측 대회 참여 보고임. 로봇 무관함</td></tr>
<tr><td>693</td><td><a href='https://arxiv.org/abs/2612.00911'>Fairness Labels on Synthetic Tables: The Causal Graph Sets the Price of Parity</a></td><td>20</td><td>0</td><td>LG</td><td>합성 표의 fairness와 인과 그래프 관계 분석임. 로봇 무관함</td></tr>
<tr><td>694</td><td><a href='https://arxiv.org/abs/2612.00918'>Sensitivity of Clinical Release Decisions to Scarce-Label Recalibration</a></td><td>20</td><td>0</td><td>LG</td><td>임상 AI 재보정 민감도임. 로봇 무관함</td></tr>
<tr><td>695</td><td><a href='https://arxiv.org/abs/2612.00931'>Oracle Heterogeneity Is Not Contextual Learnability: A Pre-Action Authorization Gate for Small-Data Clinical Policies</a></td><td>20</td><td>0</td><td>LG</td><td>소규모 임상 정책 학습 가능성 점검 gate임. 로봇 무관함</td></tr>
<tr><td>696</td><td><a href='https://arxiv.org/abs/2612.00951'>If You Catch My Drift: Understanding Temporal Shift in Neural Risk Prediction</a></td><td>20</td><td>0</td><td>LG</td><td>건강 기록 시간 drift 분석임. 로봇 무관함</td></tr>
<tr><td>697</td><td><a href='https://arxiv.org/abs/2612.01864'>PerturbAlign: Adaptive Multi-Reference Learning for Cell Perturbation Response Prediction with LLMs</a></td><td>20</td><td>0</td><td>LG</td><td>LLM 기반 세포 perturbation 반응 예측임. 생물학 응용이고 로봇과 무관함</td></tr>
<tr><td>698</td><td><a href='https://arxiv.org/abs/2612.02099'>Beyond Fisher Information: The Geometry of Computational Recoverability</a></td><td>20</td><td>0</td><td>LG</td><td>Fisher 정보를 넘어선 복원 가능성의 기하 이론임. 로봇과 무관함</td></tr>
<tr><td>699</td><td><a href='https://arxiv.org/abs/2612.02328'>Elastic Coding: Robust Maximal Coding Rate Reduction under Label Noise</a></td><td>20</td><td>0</td><td>LG</td><td>label noise 하 MCR2 robustness 분석임. 로봇과 무관함</td></tr>
<tr><td>700</td><td><a href='https://arxiv.org/abs/2612.02402'>Auditing Geometric Change in Grokking: Centroid Configuration versus Within-Class Geometry</a></td><td>20</td><td>0</td><td>LG</td><td>grokking 기하 변화를 centroid와 within-class로 분리함. 소규모 modular addition 분석임</td></tr>
<tr><td>701</td><td><a href='https://arxiv.org/abs/2612.01198'>NeuroBlu Medication Insights Model: Expert-Reviewed LLM Pre-Annotation and Quantization for Efficient Medication Extraction from Clinical Notes</a></td><td>20</td><td>0</td><td>NLP</td><td>임상 노트 약물 추출 양자화, 로봇과 무관한 응용임</td></tr>
<tr><td>702</td><td><a href='https://arxiv.org/abs/2612.01682'>A Hands-On Introduction to Modern Decoder-Only Transformers</a></td><td>20</td><td>0</td><td>NLP</td><td>decoder-only Transformer 입문 튜토리얼, 새 기여 없음</td></tr>
<tr><td>703</td><td><a href='https://arxiv.org/abs/2612.01863'>Weighted Intra-Text Coherence as a Measure of Topic Models&#x27; Interpretability</a></td><td>20</td><td>0</td><td>NLP</td><td>토픽 모델 coherence 측정, 로봇과 무관함</td></tr>
<tr><td>704</td><td><a href='https://arxiv.org/abs/2612.02263'>Understanding the Impact of Label Space Design in Named Entity Recognition</a></td><td>20</td><td>0</td><td>NLP</td><td>NER 레이블 공간 설계 비교, 로봇과 무관함</td></tr>
<tr><td>705</td><td><a href='https://arxiv.org/abs/2612.02310'>Symbolic Category Entropy: A New Entropy Metric for Order-Sensitive Narrative Semantics</a></td><td>20</td><td>0</td><td>NLP</td><td>서사 의미 entropy 지표, 로봇과 무관함</td></tr>
<tr><td>706</td><td><a href='https://arxiv.org/abs/2612.00262'>INTERACT-Med: Clinically Grounded and Controllable Patient Simulation for Medical Agent Evaluation</a></td><td>20</td><td>0</td><td>NLP</td><td>의료 agent 환자 시뮬레이터, 로봇과 무관함</td></tr>
<tr><td>707</td><td><a href='https://arxiv.org/abs/2612.00686'>LASSI-Verify: Adaptive Empirical Verification of LLM-Generated Parallel Scientific Code Transformations</a></td><td>20</td><td>0</td><td>NLP</td><td>병렬 과학 코드 변환 검증, 로봇과 무관함</td></tr>
<tr><td>708</td><td><a href='https://arxiv.org/abs/2612.00744'>DiffDiag: Diffusion-Guided Symptom Inquiry for LLM-based Medical Consultation</a></td><td>20</td><td>0</td><td>NLP</td><td>diffusion 기반 의료 문진, 로봇과 무관함</td></tr>
<tr><td>709</td><td><a href='https://arxiv.org/abs/2612.00874'>Decision Intelligence Framework: High-Stakes Decision-Making through a Layered Architecture for Governing AI</a></td><td>20</td><td>0</td><td>AI</td><td>AI 의사결정 거버넌스 프레임워크, 개념 위주임</td></tr>
<tr><td>710</td><td><a href='https://arxiv.org/abs/2612.01014'>The economist dresses in forty tokens</a></td><td>20</td><td>0</td><td>NLP</td><td>추론 모델의 심리 실험 재현, 로봇과 무관함</td></tr>
<tr><td>711</td><td><a href='https://arxiv.org/abs/2612.01304'>Hybridizing Large Language Models and Ontologies for the Automated Generation of XR Learning Scenarios</a></td><td>20</td><td>0</td><td>AI</td><td>XR 학습 시나리오 LLM+온톨로지 생성, 로봇과 무관함</td></tr>
<tr><td>712</td><td><a href='https://arxiv.org/abs/2612.01493'>Prompt-Induced Residual Trajectories: A Schema-Free Framework for Latent Dimension Discovery with Large Language Models</a></td><td>20</td><td>0</td><td>NLP</td><td>LLM 잠재 차원 발견 프레임워크, 로봇과 무관함</td></tr>
<tr><td>713</td><td><a href='https://arxiv.org/abs/2612.01565'>Disentangling Persistence, Direction, and Environmental Change in Competitive Battle Royale: A Multiscale Analysis of Apex Legends</a></td><td>20</td><td>0</td><td>LG</td><td>배틀로얄 이동 패턴 분석, 로봇과 무관함</td></tr>
<tr><td>714</td><td><a href='https://arxiv.org/abs/2612.02335'>HomePeace: A Family-Conflict AI Helper Built on a 4B Model Trained with RL</a></td><td>20</td><td>0</td><td>RL</td><td>가족 갈등 helper 4B RL, 로봇과 무관함</td></tr>
<tr><td>715</td><td><a href='https://arxiv.org/abs/2612.02354'>AutoCon: A Multi-Agent System for Autonomous Clinical Model Post-Training</a></td><td>20</td><td>0</td><td>AI</td><td>임상 모델 post-training agent, 로봇과 무관함</td></tr>
<tr><td>716</td><td><a href='https://arxiv.org/abs/2612.01700'>Optimal coverage of outdoor events using aerial robots</a></td><td>18</td><td>3</td><td>Multi-Robot</td><td>항공 촬영 드론 task 할당의 다항 시간 알고리즘임. 이론이고 학습과 무관함</td></tr>
<tr><td>717</td><td><a href='https://arxiv.org/abs/2612.01788'>Joint SAGIN Resource Allocation and Multi-Agent Path Finding for Digital-Twin-Supported Remote Robotic Applications</a></td><td>18</td><td>3</td><td>Multi-Robot</td><td>SAGIN 자원 할당과 MAPF 결합 통신 연구임. 로봇 학습과 거리 있음</td></tr>
<tr><td>718</td><td><a href='https://arxiv.org/abs/2612.00924'>TarCoNet: Target-conditioned contextual competition for surgical action triplet segmentation</a></td><td>18</td><td>2</td><td>CV</td><td>수술 action triplet segmentation module로 1~2 AP 개선에 그침</td></tr>
<tr><td>719</td><td><a href='https://arxiv.org/abs/2612.01291'>Beyond a Single Score: No-reference Multi-dimensional Geometric Quality Assessment of Denoised Point Clouds</a></td><td>18</td><td>1</td><td>3D Vision</td><td>denoised point cloud 품질 평가 dataset과 network로 로보틱스와 거리가 멈</td></tr>
<tr><td>720</td><td><a href='https://arxiv.org/abs/2612.00786'>PanWSR: Frequency Conditioned Wavelet Scale Recurrent Fusion for Pansharpening</a></td><td>18</td><td>0</td><td>CV</td><td>pansharpening 네트워크 설계로 로보틱스와 무관함</td></tr>
<tr><td>721</td><td><a href='https://arxiv.org/abs/2612.00861'>Data-Driven Imaging as Fixed-Point Feasibility Problem: A Unified Projected Landweber Method with Convergence Guarantees</a></td><td>18</td><td>0</td><td>CV</td><td>영상 역문제용 fixed-point 이론이며 로보틱스와 무관함</td></tr>
<tr><td>722</td><td><a href='https://arxiv.org/abs/2612.01004'>Not All Noise Is Harmful: Towards Perception-Aware and Controllable Joint RAW Image Denoising and Demosaicing</a></td><td>18</td><td>0</td><td>CV</td><td>RAW 영상 denoising/demosaicing 제어 가능 방법으로 로보틱스와 무관함</td></tr>
<tr><td>723</td><td><a href='https://arxiv.org/abs/2612.01070'>DRONE: Diffractive Optical Neural Networks for Ultra-Light-Weight Medical Image Segmentation</a></td><td>18</td><td>0</td><td>CV</td><td>광학 신경망 의료 분할 시뮬레이션으로 로보틱스와 무관함</td></tr>
<tr><td>724</td><td><a href='https://arxiv.org/abs/2612.01158'>HeRDA: Healthy-Reference Domain Adaptation for Plant Disease Diagnosis</a></td><td>18</td><td>0</td><td>CV</td><td>식물 질병 진단 도메인 적응으로 로보틱스와 무관함</td></tr>
<tr><td>725</td><td><a href='https://arxiv.org/abs/2612.01209'>CardiacJEPA: Structure-Aware Joint Embedding Prediction for Cardiac Representation Learning</a></td><td>18</td><td>0</td><td>CV</td><td>심장 표면 JEPA 표현 학습으로 의료 응용에 한정됨</td></tr>
<tr><td>726</td><td><a href='https://arxiv.org/abs/2612.01345'>Boundary Accuracy Does Not Predict Grading Correctness: A Controlled Error-Injection Study, Metric Audit and Pre-Registered Verdict on Meibomian Gland Segmentation</a></td><td>18</td><td>0</td><td>CV</td><td>마이봄샘 분할 지표 감사로 의료 분석에 한정되고 로보틱스와 무관함</td></tr>
<tr><td>727</td><td><a href='https://arxiv.org/abs/2612.01351'>Focus then Discriminate: Discrepancy-Guided Visual Refinement for Multi-modal Vehicle Re-Identification</a></td><td>18</td><td>0</td><td>CV</td><td>multi-modal 차량 재식별 module 개선으로 incremental임</td></tr>
<tr><td>728</td><td><a href='https://arxiv.org/abs/2612.01474'>KENT: Accessory-Based Identity Masking for Privacy-Preserving 3D Facial Avatars</a></td><td>18</td><td>0</td><td>3D Vision</td><td>3D 아바타 개인정보 보호용 액세서리 최적화로 로보틱스와 무관함</td></tr>
<tr><td>729</td><td><a href='https://arxiv.org/abs/2612.01533'>DualSight: Learning to Disentangle Artifact and Semantic Features for Detection of Diffusion-Generated Images</a></td><td>18</td><td>0</td><td>CV</td><td>diffusion 생성 이미지 탐지로 로보틱스와 무관함</td></tr>
<tr><td>730</td><td><a href='https://arxiv.org/abs/2612.00456'>Adaptive Data Profiling with ML-Based Quality Checks for ETL Pipeline Quality and Cost Optimization</a></td><td>18</td><td>0</td><td>LG</td><td>ETL 품질 검사임. 로봇 무관함</td></tr>
<tr><td>731</td><td><a href='https://arxiv.org/abs/2612.00659'>Towards Transparent Semantic Communications: The Role of Explainable AI and VLMs in 6G</a></td><td>18</td><td>0</td><td>LG</td><td>6G semantic communication에서 XAI와 VLM 역할 논의임. 로봇 무관함</td></tr>
<tr><td>732</td><td><a href='https://arxiv.org/abs/2612.00882'>Blind Equalization for Underwater Acoustic Channels Using Bernoulli Sparse Variational Autoencoders</a></td><td>18</td><td>0</td><td>LG</td><td>수중 음향 채널 equalization임. 통신 도메인임</td></tr>
<tr><td>733</td><td><a href='https://arxiv.org/abs/2612.00936'>New Product Forecasting in CPG &amp; Retail</a></td><td>18</td><td>0</td><td>LG</td><td>소매 신제품 수요 예측임. 로봇 무관함</td></tr>
<tr><td>734</td><td><a href='https://arxiv.org/abs/2612.01034'>Do Longer Site Histories and Neighbour Data Add Up? Overlapping Information In Short-term Photovoltaic Forecasting and Sample-conditioned Input Gating</a></td><td>18</td><td>0</td><td>LG</td><td>태양광 발전 예측 정보 중복 분석임. 로봇 무관함</td></tr>
<tr><td>735</td><td><a href='https://arxiv.org/abs/2612.01058'>Does Cross-Panel Pretraining Transfer Under Marker Heterogeneity? A Large-Scale Empirical Study in Clinical Flow Cytometry</a></td><td>18</td><td>0</td><td>LG</td><td>유세포 분석 pretraining 전이 연구임. 로봇 무관함</td></tr>
<tr><td>736</td><td><a href='https://arxiv.org/abs/2612.01088'>Fine-Tuning GridSFM Efficiently: Low-Rank Adaptation of Neural Surrogates for AC Optimal Power Flow</a></td><td>18</td><td>0</td><td>LG</td><td>전력 흐름 surrogate LoRA 적응임. 로봇 무관함</td></tr>
<tr><td>737</td><td><a href='https://arxiv.org/abs/2612.01103'>LagFormer: Regressing Periods from Sparse, Irregularly Sampled Series</a></td><td>18</td><td>0</td><td>LG</td><td>불규칙 시계열 주기 추정임. 천문 등 도메인 특화임</td></tr>
<tr><td>738</td><td><a href='https://arxiv.org/abs/2612.01166'>Privacy-Preserving Hierarchical Forecasting</a></td><td>18</td><td>0</td><td>LG</td><td>privacy 보존 계층 예측임. 로봇 무관함</td></tr>
<tr><td>739</td><td><a href='https://arxiv.org/abs/2612.01328'>Reliable evaluation for small molecule machine learning</a></td><td>18</td><td>0</td><td>LG</td><td>소분자 ML 평가 신뢰성임. 로봇 무관함</td></tr>
<tr><td>740</td><td><a href='https://arxiv.org/abs/2612.01357'>A Smartphone Photoplethysmography Foundation Model for Multidimensional Health Assessment</a></td><td>18</td><td>0</td><td>LG</td><td>스마트폰 PPG 건강 평가 foundation model임. 로보틱스와 무관한 의료 응용임</td></tr>
<tr><td>741</td><td><a href='https://arxiv.org/abs/2612.01484'>A Bayesian Approach to Reference Open-set Label Shift Estimation with Dynamic Adaptation</a></td><td>18</td><td>0</td><td>LG</td><td>open-set label shift 사전확률 추정 베이지안 방법임. CIFAR 실험뿐임</td></tr>
<tr><td>742</td><td><a href='https://arxiv.org/abs/2612.01544'>CSDD: Class-wise Shapley Contribution Dispersion for Free-Rider Defense in Federated Classification</a></td><td>18</td><td>0</td><td>LG</td><td>federated learning의 free-rider 방어 기법임. 로봇과 무관함</td></tr>
<tr><td>743</td><td><a href='https://arxiv.org/abs/2612.01885'>Uncertainty-Aware Classifier Accuracy Prediction under Prior Probability Shift</a></td><td>18</td><td>0</td><td>LG</td><td>prior shift 하 classifier accuracy 예측에 불확실성을 붙임. 로봇과 무관함</td></tr>
<tr><td>744</td><td><a href='https://arxiv.org/abs/2612.02147'>Logic Gate Graph Neural Networks with Exact Count-Preserving Rules</a></td><td>18</td><td>0</td><td>LG</td><td>logic gate GNN으로 정확한 규칙을 추출함. 로봇과 무관함</td></tr>
<tr><td>745</td><td><a href='https://arxiv.org/abs/2612.02346'>Learned Handed Frames for Chirality-Aware Equivariant Molecular Diffusion</a></td><td>18</td><td>0</td><td>Generative</td><td>분자 chirality diffusion용 learned frame임. 로봇과 무관함</td></tr>
<tr><td>746</td><td><a href='https://arxiv.org/abs/2612.01008'>From Hosted Models to Open-Weight Judges: GauntletScore Sovereign Reaches 79.55 on LLM-AggreFact</a></td><td>18</td><td>0</td><td>NLP</td><td>기존 hosted 모델과 통계적으로 구분되지 않는 점수 보고이고 구성요소가 비공개임, 로봇과 무관함</td></tr>
<tr><td>747</td><td><a href='https://arxiv.org/abs/2612.01419'>Language diversity displays divergent patterns across the global digital divide</a></td><td>18</td><td>0</td><td>NLP</td><td>언어 다양성 디지털 격차 분석, 로봇과 무관함</td></tr>
<tr><td>748</td><td><a href='https://arxiv.org/abs/2612.01794'>Saidzoda-Uzbek-EmbeddingGemma-300M: Generated Questions Close the Gap on Generated Tests, Not on Belebele</a></td><td>18</td><td>0</td><td>NLP</td><td>우즈벡어 임베딩 fine-tuning, 데이터셋 특화임</td></tr>
<tr><td>749</td><td><a href='https://arxiv.org/abs/2612.01807'>UzBLiMP: A Benchmark of Linguistic Minimal Pairs for Uzbek in Three Alphabets</a></td><td>18</td><td>0</td><td>NLP</td><td>우즈벡어 minimal pair 벤치마크, 로봇과 무관함</td></tr>
<tr><td>750</td><td><a href='https://arxiv.org/abs/2612.01856'>DEBISS-eval: Expert-Annotated Assessment of Brazilian Portuguese Debate Data for LLM Evaluation</a></td><td>18</td><td>0</td><td>NLP</td><td>포르투갈어 토론 평가 벤치마크, 로봇과 무관함</td></tr>
<tr><td>751</td><td><a href='https://arxiv.org/abs/2612.00337'>SLED: Evaluating LLMs as Answerers and Judges for Low-Resource Domain-Specific Legal QAs</a></td><td>18</td><td>0</td><td>NLP</td><td>법률 QA 평가, 로봇과 무관함</td></tr>
<tr><td>752</td><td><a href='https://arxiv.org/abs/2612.00544'>Not Worth the Effort: Generative AI and Effort Opacity in Collaborative Work</a></td><td>18</td><td>0</td><td>AI</td><td>생성 AI와 노력 불투명성 연구, 로봇과 무관함</td></tr>
<tr><td>753</td><td><a href='https://arxiv.org/abs/2612.00613'>A Multi-Agent Artificial Intelligence Platform for Integrating State-of-the-Art AI Forecasting Models in the Atmospheric Sciences</a></td><td>18</td><td>0</td><td>AI</td><td>대기과학 예보 멀티 agent 플랫폼, 로봇과 무관함</td></tr>
<tr><td>754</td><td><a href='https://arxiv.org/abs/2612.00963'>SmartGridBench: MCP-Based Industrial Agent Benchmarking for Smart Grid Transformer Operations</a></td><td>18</td><td>0</td><td>NLP</td><td>스마트 그리드 agent 벤치마크, 로봇과 무관함</td></tr>
<tr><td>755</td><td><a href='https://arxiv.org/abs/2612.01020'>DiagRare-Bench: Separating Disease Priors from Patient Evidence in Language Models for Clinical Diagnosis</a></td><td>18</td><td>0</td><td>NLP</td><td>희귀질환 진단 벤치마크, 로봇과 무관함</td></tr>
<tr><td>756</td><td><a href='https://arxiv.org/abs/2612.01127'>GCP: A Safety-Aware, Payment-Agnostic Commerce Protocol for Automotive and Mobility Agents</a></td><td>18</td><td>0</td><td>AI</td><td>자동차 commerce 프로토콜, 로봇과 무관함</td></tr>
<tr><td>757</td><td><a href='https://arxiv.org/abs/2612.01130'>Benchmarking Small Language Models for Legal Retrieval-Augmented Generation: Structural Validity, Citation Compliance, and Inference Efficiency</a></td><td>18</td><td>0</td><td>NLP</td><td>법률 RAG 소형 모델 벤치마크, 로봇과 무관함</td></tr>
<tr><td>758</td><td><a href='https://arxiv.org/abs/2612.01212'>MedResearch: A Screening-Guided Agent for Medical Deep Research</a></td><td>18</td><td>0</td><td>NLP</td><td>의료 deep research agent, 로봇과 무관함</td></tr>
<tr><td>759</td><td><a href='https://arxiv.org/abs/2612.01413'>3AGameFactory-GameBench: A Benchmark for Evaluating LLMs&#x27; Real-World Game Development Capabilities</a></td><td>18</td><td>0</td><td>NLP</td><td>게임 개발 LLM 벤치마크, 로봇과 무관함</td></tr>
<tr><td>760</td><td><a href='https://arxiv.org/abs/2612.01813'>Verify-Before-Fuse: Cross-Modal Compatibility Verification and Adaptive Fusion for In-the-Wild Multimodal Depression Detection</a></td><td>18</td><td>0</td><td>Multimodal</td><td>우울 탐지 멀티모달 fusion, 로봇과 무관함</td></tr>
<tr><td>761</td><td><a href='https://arxiv.org/abs/2612.02356'>Sage-Med-Harness: Scaling Medical Agents with a Co-Evolving Component Ecosystem</a></td><td>18</td><td>0</td><td>AI</td><td>의료 agent 하네스, 로봇과 무관함</td></tr>
<tr><td>762</td><td><a href='https://arxiv.org/abs/2612.02409'>The 48 Laws of LLM Power: Benchmarking and Mitigating Machiavellian Agent Advice</a></td><td>18</td><td>0</td><td>NLP</td><td>Machiavellian 조언 벤치마크, 로봇과 무관함</td></tr>
<tr><td>763</td><td><a href='https://arxiv.org/abs/2612.00958'>Surgical action triplet segmentation with additional frame-labeled training images: A paired evaluation of detection and instrument-level action attribution</a></td><td>15</td><td>1</td><td>CV</td><td>수술 triplet 분할에서 frame 라벨 추가 효과를 비교한 소규모 분석임</td></tr>
<tr><td>764</td><td><a href='https://arxiv.org/abs/2612.00768'>DACE-Bench: Evaluating Vision-Language Models in Dentistry from Atomic Capabilities to Composite Clinical Tasks</a></td><td>15</td><td>0</td><td>Multimodal</td><td>치과 VLM benchmark로 로보틱스와 무관함</td></tr>
<tr><td>765</td><td><a href='https://arxiv.org/abs/2612.00780'>TED-Fuse: Tri-Expert Dynamic Evidential Fusion for Carotid Ultrasound Stroke Risk Stratification</a></td><td>15</td><td>0</td><td>CV</td><td>경동맥 초음파 위험 분류로 로보틱스와 무관함</td></tr>
<tr><td>766</td><td><a href='https://arxiv.org/abs/2612.01043'>Medical Image Sequence Augmentation Guided by Cross-Slice Structural Attention</a></td><td>15</td><td>0</td><td>CV</td><td>의료영상 시퀀스 augmentation으로 로보틱스와 무관함</td></tr>
<tr><td>767</td><td><a href='https://arxiv.org/abs/2612.01221'>Euler-LUT: Deep Unfolding with Complex Lookup Priors for Pansharpening</a></td><td>15</td><td>0</td><td>CV</td><td>pansharpening 네트워크 설계로 로보틱스와 무관함</td></tr>
<tr><td>768</td><td><a href='https://arxiv.org/abs/2612.01256'>3D Texture Restoration based Pair-Data Generation for Dental Implant Planning</a></td><td>15</td><td>0</td><td>CV</td><td>치과 임플란트 계획용 CBCT 복원으로 로보틱스와 무관함</td></tr>
<tr><td>769</td><td><a href='https://arxiv.org/abs/2612.01292'>TKRL: Targeted Knowledge Rectification Learning Against Teacher-Originated Defects in Domain Continual Segmentation</a></td><td>15</td><td>0</td><td>CV</td><td>의료 domain continual 분할로 로보틱스와 무관함</td></tr>
<tr><td>770</td><td><a href='https://arxiv.org/abs/2612.01293'>Causality-Adjusted Data Augmentation for Domain Continual Medical Image Segmentation</a></td><td>15</td><td>0</td><td>CV</td><td>의료 domain continual 분할의 인과 증강으로 로보틱스와 무관함</td></tr>
<tr><td>771</td><td><a href='https://arxiv.org/abs/2612.01347'>CoG-Bio:Adapting Vision Foundation Models for Structured Ultrasound Biometry</a></td><td>15</td><td>0</td><td>CV</td><td>초음파 biometry landmark 보정으로 로보틱스와 무관함</td></tr>
<tr><td>772</td><td><a href='https://arxiv.org/abs/2612.01417'>uniAtlas: Training-Free Universal Multimodal Atlas Building</a></td><td>15</td><td>0</td><td>CV</td><td>의료영상 atlas 구축으로 로보틱스와 무관함</td></tr>
<tr><td>773</td><td><a href='https://arxiv.org/abs/2612.01507'>SPIRE: Spatially-grounded Progressive Injection with Reciprocal Exchange for Medical Reasoning Segmentation</a></td><td>15</td><td>0</td><td>Multimodal</td><td>의료 reasoning segmentation module 조합으로 로보틱스와 무관함</td></tr>
<tr><td>774</td><td><a href='https://arxiv.org/abs/2612.01524'>ClassTell: Universal Text-Promptable Finding Classification in 3D Medical Images</a></td><td>15</td><td>0</td><td>Multimodal</td><td>3D 의료영상 소견 분류로 로보틱스와 무관함</td></tr>
<tr><td>775</td><td><a href='https://arxiv.org/abs/2612.01662'>Evaluating Super-Resolution Models for Real-World Sentinel-2 Applications: A Case Study</a></td><td>15</td><td>0</td><td>CV</td><td>위성 super-resolution 비교 연구로 로보틱스와 무관함</td></tr>
<tr><td>776</td><td><a href='https://arxiv.org/abs/2612.01468'>Pruning Redundant Literals in Tsetlin Machines via Minimal Co-Firing Clauses</a></td><td>15</td><td>0</td><td>LG</td><td>Tsetlin Machine의 literal 가지치기임. 틈새 주제이고 로봇과 무관함</td></tr>
<tr><td>777</td><td><a href='https://arxiv.org/abs/2612.01571'>RADA: Residual-Aware Dual Adaptation for Online Traffic Allocation in E-Commerce</a></td><td>15</td><td>0</td><td>LG</td><td>전자상거래 트래픽 할당 최적화임. 로봇과 무관한 산업 응용임</td></tr>
<tr><td>778</td><td><a href='https://arxiv.org/abs/2612.01714'>A Sealed Benchmark for Forecasting Training-Recipe Gains at Small Scale</a></td><td>15</td><td>0</td><td>CV</td><td>학습 recipe 이득 예측 benchmark임. 소규모 CNN 한정이고 부정적 결과 위주임</td></tr>
<tr><td>779</td><td><a href='https://arxiv.org/abs/2612.01795'>Poetics: A Unified Training Framework for Generative Patient Models</a></td><td>15</td><td>0</td><td>LG</td><td>임상 환자 생성 모델 학습 프레임워크임. 로봇과 무관함</td></tr>
<tr><td>780</td><td><a href='https://arxiv.org/abs/2612.01844'>A Hybrid Equivariant-Scalar Message Passing Framework for Geometric Molecular Graphs</a></td><td>15</td><td>0</td><td>LG</td><td>분자 그래프용 equivariant와 scalar message passing 혼합임. 로봇과 무관함</td></tr>
<tr><td>781</td><td><a href='https://arxiv.org/abs/2612.01868'>Adaptive Hierarchical Robust Model Selection: The Cost of Certification under Grouped Evaluation</a></td><td>15</td><td>0</td><td>LG</td><td>그룹 평가 하의 robust 모델 선택 통계 방법임. 로봇과 무관함</td></tr>
<tr><td>782</td><td><a href='https://arxiv.org/abs/2612.01905'>Molecular Uncertainty Gradients: Exact Decomposition of Predictive Variance Onto Molecular Substructures</a></td><td>15</td><td>0</td><td>LG</td><td>분자 예측 불확실성을 원자별로 분해함. 화학 응용이고 로봇과 무관함</td></tr>
<tr><td>783</td><td><a href='https://arxiv.org/abs/2612.01977'>L-TSF: A Time Series Forecasting Model Designed via Logical Reasoning</a></td><td>15</td><td>0</td><td>LG</td><td>LLM 기반 시계열 예측의 파라미터 선택 학습임. 논리 프레임이 장식적이고 로봇과 무관함</td></tr>
<tr><td>784</td><td><a href='https://arxiv.org/abs/2612.02241'>Supervised Learning with Hidden Correspondences</a></td><td>15</td><td>0</td><td>LG</td><td>숨겨진 대응 관계 하의 supervised learning 이론임. 로봇과 무관함</td></tr>
<tr><td>785</td><td><a href='https://arxiv.org/abs/2612.02281'>TC-GNN-Flow: Relational Coupling Flows with Calibrated Intervals for Traffic Forecasting</a></td><td>15</td><td>0</td><td>LG</td><td>교통량 예측용 coupling flow임. 로봇과 무관함</td></tr>
<tr><td>786</td><td><a href='https://arxiv.org/abs/2612.00254'>What Do Evaluations of LLM Defenses Report? An Audit of Papers on Jailbreak and Prompt Injection Defenses</a></td><td>15</td><td>0</td><td>NLP</td><td>jailbreak 방어 논문의 평가 보고를 감사함. 로봇과 무관함</td></tr>
<tr><td>787</td><td><a href='https://arxiv.org/abs/2612.01283'>Augmented Reality for Lexical Learning in French as a Foreign Language: The Textbook Story as a Support for Interactive Reading in the Second Year of Middle School</a></td><td>15</td><td>0</td><td>NLP</td><td>AR 프랑스어 어휘 교육 연구, 로봇과 무관함</td></tr>
<tr><td>788</td><td><a href='https://arxiv.org/abs/2612.01462'>From Treatment Diary of Frozen Shoulder to Knowledge Graph: LLM-Based Information Extraction</a></td><td>15</td><td>0</td><td>NLP</td><td>견갑 질환 일기 지식 그래프 추출, 로봇과 무관함</td></tr>
<tr><td>789</td><td><a href='https://arxiv.org/abs/2612.01982'>Evaluating Sparse, Dense, and Hybrid Retrieval-Augmented Generation for Sinhala Question Answering</a></td><td>15</td><td>0</td><td>NLP</td><td>싱할라어 RAG 비교 평가, 로봇과 무관함</td></tr>
<tr><td>790</td><td><a href='https://arxiv.org/abs/2612.02158'>The semantics of grammatical features as an indicator of students&#x27; performance in Critical Online Reasoning tasks in economics</a></td><td>15</td><td>0</td><td>NLP</td><td>학생 추론 과제 문법 특징 분석, 로봇과 무관함</td></tr>
<tr><td>791</td><td><a href='https://arxiv.org/abs/2612.02279'>Cognitive-Biometric Recognition from Language Usage: A Feasibility Study</a></td><td>15</td><td>0</td><td>NLP</td><td>언어 사용 기반 생체 인식 타당성 연구, 로봇과 무관함</td></tr>
<tr><td>792</td><td><a href='https://arxiv.org/abs/2612.01018'>CytoAgent: An Agentic AI System Integrating Multiple Diagnostic Tools for Pulmonary Cytology</a></td><td>15</td><td>0</td><td>CV</td><td>폐 세포진 진단 agent, 로봇과 무관함</td></tr>
<tr><td>793</td><td><a href='https://arxiv.org/abs/2612.01323'>Revisiting Self-Attention via Tailored Late-Interaction for Basket Completion: Modeling Product Complementarity and Purchase Intent in Retail</a></td><td>15</td><td>0</td><td>LG</td><td>소매 basket completion attention, 로봇과 무관함</td></tr>
<tr><td>794</td><td><a href='https://arxiv.org/abs/2612.01631'>From Process Logs to Overload Decisions: Modeling and Controlled Stress Probing</a></td><td>15</td><td>0</td><td>AI</td><td>프로세스 로그 과부하 결정, 로봇과 무관함</td></tr>
<tr><td>795</td><td><a href='https://arxiv.org/abs/2612.01839'>What Should AI-Based Knowledge Systems Actually Capture? Rethinking Michael Polanyi&#x27;s and Ikujiro Nonaka&#x27;s &amp; Hirotaka Takeuchi&#x27;s concept of Tacit Knowledge as a Prerequisite for System Design and Usage</a></td><td>15</td><td>0</td><td>AI</td><td>암묵지 개념 논의, 로봇과 무관함</td></tr>
<tr><td>796</td><td><a href='https://arxiv.org/abs/2612.01852'>MQTO: A Connector Ontology for Cross-Domain Manufacturing Quality Troubleshooting</a></td><td>15</td><td>0</td><td>AI</td><td>제조 품질 온톨로지, 로봇과 무관함</td></tr>
<tr><td>797</td><td><a href='https://arxiv.org/abs/2612.01897'>SynPath-MAS: Multi-Agent Generation of Patient-Specific Clinical Pathways After Emergency Department Admission</a></td><td>15</td><td>0</td><td>AI</td><td>응급실 임상 경로 멀티 agent, 로봇과 무관함</td></tr>
<tr><td>798</td><td><a href='https://arxiv.org/abs/2612.02096'>On the Robust Generation of Synthetic Financial Statements</a></td><td>15</td><td>0</td><td>LG</td><td>합성 재무제표 생성, 로봇과 무관함</td></tr>
<tr><td>799</td><td><a href='https://arxiv.org/abs/2612.02381'>Explainable Modeling of Picture Description Behavior with Vision-Language Alignment for Alzheimer&#x27;s Detection</a></td><td>15</td><td>0</td><td>Multimodal</td><td>알츠하이머 그림 묘사 탐지, 로봇과 무관함</td></tr>
<tr><td>800</td><td><a href='https://arxiv.org/abs/2612.00453'>Mapping Slums from Satellite Imagery using Machine Learning</a></td><td>12</td><td>0</td><td>CV</td><td>위성영상 슬럼 지도 작성 학위논문으로 로보틱스와 무관함</td></tr>
<tr><td>801</td><td><a href='https://arxiv.org/abs/2612.00746'>Towards AI-Driven High-Fidelity Virtual Colonoscopy through Accurate Colon Lumen Segmentation</a></td><td>12</td><td>0</td><td>CV</td><td>대장 lumen 분할로 의료 응용에 한정됨</td></tr>
<tr><td>802</td><td><a href='https://arxiv.org/abs/2612.01054'>Boston Bowel Preparation Scale-Guided Semantic Priors for Prompt-Free Fecal Segmentation in Colonoscopy Images</a></td><td>12</td><td>0</td><td>CV</td><td>대장내시경 분변 분할로 로보틱스와 무관함</td></tr>
<tr><td>803</td><td><a href='https://arxiv.org/abs/2612.01246'>Plurality, Framing, and Evidence Boundaries in AI-Generated Museum Interpretation: A Qwen3-VL Diagnostic Study</a></td><td>12</td><td>0</td><td>Multimodal</td><td>박물관 해설 생성 진단 연구로 로보틱스와 무관함</td></tr>
<tr><td>804</td><td><a href='https://arxiv.org/abs/2612.01606'>E-NeuroNet: An Efficient 3D Convolutional Neural Network for Fast and Accurate Segmentation of Neuroimages</a></td><td>12</td><td>0</td><td>CV</td><td>2021년 뇌영상 분할 CNN 아카이브로 로보틱스와 무관함</td></tr>
<tr><td>805</td><td><a href='https://arxiv.org/abs/2612.01423'>QuadML: A General-Purpose, Open-Source Executable Machine Learning Framework for Tabular Data</a></td><td>12</td><td>0</td><td>LG</td><td>tabular 데이터용 no-code ML 도구임. 연구 기여가 시스템 소개 수준임</td></tr>
<tr><td>806</td><td><a href='https://arxiv.org/abs/2612.01729'>Certifying Remaining AUC with Selective Verification</a></td><td>12</td><td>0</td><td>LG</td><td>AUC gap 인증 통계 방법임. 의료 조사 데이터 응용이고 로봇과 무관함</td></tr>
<tr><td>807</td><td><a href='https://arxiv.org/abs/2612.01768'>DART: Diffusion and AutoRegressive Modeling for Trace Reconstruction in DNA Data Storage</a></td><td>12</td><td>0</td><td>Generative</td><td>DNA 저장 trace 복원용 diffusion과 autoregressive 결합임. 로봇과 무관함</td></tr>
<tr><td>808</td><td><a href='https://arxiv.org/abs/2612.02175'>Invertibility aware Integration of Static and Time-series data: An application to Lake Temperature Modeling</a></td><td>12</td><td>0</td><td>LG</td><td>호수 온도 예측용 LSTM임. 2022년 발표 논문이고 로봇과 무관함</td></tr>
<tr><td>809</td><td><a href='https://arxiv.org/abs/2612.00376'>Trustworthy AI for Aviation Safety: Ontology-Defined Graph Learning, Cross-Dataset Reliability, and Confidence-Based Human Oversight</a></td><td>12</td><td>0</td><td>NLP</td><td>항공 안전 서술문용 온톨로지 그래프 학습임. 로봇과 무관한 응용임</td></tr>
<tr><td>810</td><td><a href='https://arxiv.org/abs/2612.02391'>Tagging Accuracy Analysis on Part-of-Speech Taggers</a></td><td>12</td><td>0</td><td>NLP</td><td>POS tagger 정확도 비교, 새 기여 없음</td></tr>
<tr><td>811</td><td><a href='https://arxiv.org/abs/2612.00095'>A Multi-Criteria Decision Support Framework for Agricultural Fuel Demand Forecasting: Comparative Analysis of Machine Learning Approaches with Domain-Specific Feature Engineering</a></td><td>12</td><td>0</td><td>LG</td><td>농업 연료 수요 예측 응용, 기여 약함</td></tr>
<tr><td>812</td><td><a href='https://arxiv.org/abs/2612.00338'>Automatic Detection and Classification of Diabetic Retinopathy Stages Using CNN</a></td><td>10</td><td>0</td><td>CV</td><td>2017년 CNN 논문 재구성으로 기여가 없고 로보틱스와 무관함</td></tr>
<tr><td>813</td><td><a href='https://arxiv.org/abs/2612.01114'>KQT-Med: Medical Question Answering via Knowledge Quantum Transformers</a></td><td>10</td><td>0</td><td>NLP</td><td>의료 QA에 quantum 기법을 붙인 것으로 타당성 근거가 약하고 무관함</td></tr>
<tr><td>814</td><td><a href='https://arxiv.org/abs/2612.01811'>Augmenting LSTM performance on financial time series forecasting via architecture search</a></td><td>10</td><td>0</td><td>LG</td><td>금융 시계열에 LSTM NAS를 적용함. 로봇과 무관함</td></tr>
</tbody></table>

</details>
