# 오늘의 arXiv Top 15: 2026-12-04 (금)

> 대상: cs.CV, cs.LG, cs.RO, cs.CL, cs.AI 의 **New submissions 전수 평가**

**신규 논문 수: 전체 651편 → 중복 제거 후 651편 (이번 평가 대상 651편)**

| 카테고리 | New submissions |
|---|---|
| cs.CV | 247 |
| cs.LG | 114 |
| cs.RO | 106 |
| cs.CL | 71 |
| cs.AI | 113 |

---

## Top 15

### 1. S$^2$Mem: From Sparse Cues to Decision-Relevant Memory in Vision-Language-Action Models (85점)

[arXiv](https://arxiv.org/abs/2612.06133) · [PDF](https://arxiv.org/pdf/2612.06133) · [alphaXiv](https://www.alphaxiv.org/abs/2612.06133) · [프로젝트 페이지](https://jiahangbai.github.io/S2Mem/)

- **저자**: Jiahang Bai, Leyang Wang, Zixuan Huang, Wenxuan Guo, Xutao Sun, Kaixi Ying, Xiaowen Qin, Ze Chen 외 2명
- **분야**: VLA · robotics relevance 10/10 · 1차 스크리닝 85점
- **학회**: CoRL 양식 (추정) · 근거: 1단 구성, 초록 아래 'Keywords:' 줄
- **읽은 원문**: PDF 전문

> 기억이 필요한 조작 과제에서 VLA가 저장한 과거 장면을 실제로 읽고 행동에 쓰도록, 저장·적응·학습 신호 세 부분을 함께 고친 memory 구조 S²Mem을 제안함. 양팔 로봇 실험 7개 설정의 평균 성공률이 EventVLA의 39.5%에서 80.9%로 오름.

**무슨 문제인가**

덮개 밑 물건을 확인하고 다시 덮은 뒤 확인한 순서대로 집는 과제에서는 확인 순서가 달라도 지금 보이는 장면이 같음. 그래서 현재 화면만 보는 VLA는 이런 결정을 내릴 수 없음. MemoryVLA, EventVLA 같은 기존 memory VLA는 무엇을 저장할지에 집중했고, 저장한 장면을 policy가 읽고 행동을 바꿀 것이라고 가정함. 저자는 이 가정이 성립하지 않는 이유를 dual sparsity로 설명함: 결정에 필요한 장면은 잠깐만 보이고, demonstration의 행동 대부분은 현재 화면만으로 예측되어 과거를 읽는 법을 배울 학습 신호가 적음. 실제로 정답 keyframe을 넣어 줘도 VLM까지 전부 fine-tuning하면 성공률이 54.0%에 머묾.

**어떻게 푸나**

S²Mem은 Dexmal이 공개한 사전학습 VLA인 DM0.5에서 출발함. VLM이 최근 frame, 저장된 keyframe, memory query, 현재 화면과 지시문, 관절 이력을 읽고 flow-matching action expert가 행동 chunk를 출력함. memory query는 VLM 입력 열에서 현재 화면 앞에 놓이는 학습 가능한 token으로, 과거 정보를 읽어 내는 데 쓰임. 첫째, MEM(Multi-Scale Event Memory)은 최근 frame 창에서 가장 오래된 frame이 빠질 때 selector가 그 frame을 keyframe bank(최대 16장)에 남길지 정함. selector는 frame이 들어온 뒤 이어진 로봇 움직임까지 보고 판단하므로, 단순히 지나간 장면과 실제로 무엇을 확인한 장면을 가를 수 있음. 관절 이력은 DCT(discrete cosine transform) 계수로 줄여 token 8개로 넣음. 둘째, RPA(Representation-Preserving Adaptation)는 VLM의 language model은 rank 16 LoRA로만 조금 바꾸고 action expert는 전부 학습해, 사전학습된 VLM의 장면 이해 능력을 지킴. 셋째, MPE(Masked Past-Event Reconstruction)는 학습 중 과거 상호작용 시점의 frame을 memory query에서 가리고, query가 그 frame의 고정된 DINOv2 feature를 복원하도록 cosine 손실을 줌. 이 손실은 학습에만 쓰고, 별도의 history QA나 subtask 문장 annotation은 쓰지 않음.

**결과**

- RoboTwin-MeM(RoboTwin 2.0 시뮬레이션에서 덮개 밑 색처럼 잠깐 보인 정보를 기억해야 하는 양팔 과제 8개)의 평균 성공률이 96.3%임. 논문에 보고된 EventVLA는 75.2%, 같은 환경에서 다시 학습한 EventVLA는 71.3%임. 최근 frame만 쓰는 같은 backbone은 30.5%임.
- RMBench(과거 관측 1개 또는 여러 개가 필요한 조작 과제 9개)의 전체 평균이 85.3%로, EventVLA(VA only) 67.8%와 world-action model LingBot-VA 78.2%보다 높음. 여러 과거 사건이 필요한 과제 4개 평균은 92.0%임.
- 같은 backbone과 데이터로 구성 요소를 비교함. 정답 keyframe bank만 있고 query가 없을 때 VLM 전체 fine-tuning은 54.0%, RPA는 90.0%임. RPA 아래에서 query를 미래 keyframe 예측으로 학습하면 89.5%, 과거 사건 복원(MPE)으로 학습하면 96.3%임.
- Mobile ALOHA와 DOS W1 두 양팔 로봇에서 버튼 누른 횟수 세기, 숨긴 물건 찾기 등 표준 과제 5개와 버튼·컵을 바꾼 OOD 설정 2개를 평가함. 7개 설정 평균 성공률이 80.9%로, EventVLA 39.5%와 π0.5 8.6%보다 높음. 현재 입력과 관절 이력을 고정하고 과거 이미지만 바꾼 closed-loop 실험 50쌍 중 46쌍(92.0%)에서 목표 물건이 과거 이미지에 맞게 바뀜.

**한계**

selector 학습과 MPE 목표에 trajectory log의 상호작용 시점 정보가 필요함. 실로봇에서 시점 label의 10%가 틀리면 성공률이 80.9%에서 75.2%로 내려감. 모든 실험이 DM0.5 한 backbone 위에서만 이뤄졌고, RMBench에서 과거 관측 1개를 확인해 집는 Observe & Pick Up 과제는 성공률이 16.0%로 낮음. 실로봇 과제당 시행은 30회 정도이고, 코드 공개 여부는 본문에서 확인 불가함.

**누리랩 연구와의 연결**

- robot memory 연구에서 저장만으로는 부족하고 VLM 표현 보존과 과거 사건 복원 손실이 함께 필요하다는 통제 실험을 제공함. 우리 VLA memory 설계의 비교 대상과 ablation 구성으로 바로 쓸 수 있음.
- 과거 이미지만 바꿔 목표 선택이 바뀌는지 보는 closed-loop counterfactual 개입은, policy가 특정 증거에 실제로 기대는지 검사하는 counterfactual reasoning·failure diagnosis 평가 방식으로 가져올 수 있음.

*대표 그림: 위쪽 (a)는 덮개를 하나씩 열어 본 뒤 같은 현재 화면에서 첫 물건을 골라야 하는 예시로, 단일 frame VLA는 틀린 물건을 집고 S²Mem은 과거 장면을 근거로 카드를 집는 모습을 그림. 아래쪽 (b)는 MEM·RPA·MPE가 각각 맡는 접근성·해독성·의존성을 그린 개념도와 함께, RoboTwin-MeM·RMBench·실로봇 평가의 평균 성공률을 EventVLA, π0.5와 막대로 비교함.*

---

### 2. The Camera Changes the Image, Not the Physics: Learning Robot Policies from View-Independent Consequences (84점)

[arXiv](https://arxiv.org/abs/2612.05956) · [PDF](https://arxiv.org/pdf/2612.05956) · [alphaXiv](https://www.alphaxiv.org/abs/2612.05956) · [프로젝트 페이지](https://vovantuan1999a.github.io/vicol-project)

- **저자**: Tuan Van Vo, Anamika J H, Ian Reid
- **분야**: Manipulation · robotics relevance 10/10 · 1차 스크리닝 82점
- **읽은 원문**: PDF 전문

> 카메라 위치가 바뀌어도 행동이 장면에 일으키는 변화는 같다는 점을 이용해, world model이 예측한 행동 결과로 policy의 자기 행동을 평가하며 학습시킴. RoboCasa에서 처음 보는 카메라 위치의 GR00T N1.6 성공률을 imitation fine-tuning의 47.4%에서 60.3%로 올림.

**무슨 문제인가**

로봇 policy는 고정된 카메라 위치에서 학습되므로 카메라를 옮기면 과제가 같아도 자주 실패함. GR00T N1.6, π0 같은 큰 VLA도 같은 물리 상태에서 카메라가 바뀌면 다른 행동을 냄. 기존 방법은 이를 인식 문제로 보고 다른 시점 영상을 렌더링해 학습 데이터에 더하거나, 테스트 영상을 학습 시점으로 다시 렌더링하거나, 시점 간 feature를 맞춤. 이 방법들은 모두 demonstration 행동만 따라 배우므로, 새 시점에서 policy가 직접 낸 행동이 맞는지는 아무도 평가하지 않음.

**어떻게 푸나**

ViCoL(View-independent Consequence Learning)은 행동의 결과(consequence), 곧 행동이 장면을 어떻게 바꾸는지로 행동을 평가함. 먼저 Cosmos 영상 생성 모델에 행동 입력 adapter를 붙여 학습 시점 demonstration만으로 action-conditioned video world model을 만듦. 이 world model은 현재 여러 카메라 영상, 지시문, 행동 열을 받아 미래 영상을 예측함. 후보 행동은 두 가지로, demonstration 행동 하나와 같은 과제의 다른 demonstration에서 가져온 대체 행동 하나임. Consequence Teacher는 후보마다 예측 영상의 변화량을 시점별로 인코딩하고 시점 간에 pooling해 카메라와 무관한 결과 벡터를 만듦. 이 벡터는 시점끼리는 일치하고 두 행동은 구분하도록 학습됨. Consequence Critic은 영상 없이 상태와 행동 chunk만 받아 이 결과 벡터를 예측하도록 학습한 뒤 고정됨. 마지막으로 policy가 학습 시점 두 개에서 직접 낸 행동을 critic에 넣고, 그 결과가 demonstration의 결과와 가깝고 대체 행동의 결과와는 멀며 두 시점에서 같도록 학습함. 이 gradient는 critic의 행동 입력을 거쳐 policy의 vision encoder와 아래쪽 language layer로만 전달되고, 테스트 때는 policy만 실행함.

**결과**

- RoboCasa(Franka 팔로 하는 부엌 과제 24개, 과제당 30 episode)의 Random-6D 조건(외부 카메라를 학습에 없던 6자유도 위치로 옮김)에서 성공률을 잼. 같은 학습 시점으로 imitation fine-tuning한 경우와 비교해 GR00T N1.6은 47.4%에서 60.3%, π0는 14.6%에서 39.2%, Diffusion Policy는 7.6%에서 31.1%로 오름. 원래 카메라 성공률도 세 backbone 모두 오름.
- 시점 변화용 기존 방법 중 가장 높은 novel-view 성공률은 joint video-action model X-WAM의 52.1%와, 테스트 영상을 다시 렌더링하는 AnyCamVLA를 붙인 GR00T N1.6의 53.8%임. 둘 다 GR00T N1.6 + ViCoL의 60.3%보다 낮음. X-WAM은 원래 카메라에서는 78.5%로 가장 높음.
- 학습 시점으로만 학습한 world model의 예측 품질을 새 시점에서 잼. 행동을 조건으로 받는 이 모델은 영상과 행동을 함께 생성하는 Cosmos-Policy보다 실제 영상과의 지각적 차이(LPIPS, 낮을수록 좋음)가 0.244에서 0.186으로 내리고 지시 수행 점수가 66.9에서 72.5로 오름.
- 실제 Franka Research 3에서 과제 3개(접시를 식기 건조대에 세우기, 머그를 걸이에 걸기, 병뚜껑 돌려 열기)를 조건마다 50회 시도함. 카메라를 옮긴 조건에서 과제별 성공률이 fine-tuning한 GR00T N1.6의 10~16%에서 38~54%로 오름. 실행 중 카메라를 흔든 조건에서는 과제별로 0~8%에서 26~40%로 오름.

**한계**

world model과 critic을 로봇 구성마다 새로 학습해야 하고, 시뮬레이션에서는 시점을 바꿔 렌더링한 두 번째 학습 영상이 필요함. 카메라를 흔든 실로봇 조건에서는 ViCoL도 절반 넘게 실패하고, world model이 그리퍼나 물체를 변형해 그리는 실패 사례가 있음. LIBERO-Plus(LIBERO 과제에 카메라 변경, 센서 noise 등 교란 7가지를 넣은 benchmark)에서도 모든 교란 유형의 성공률이 올랐다고 하나 구체적 수치는 본문에서 확인 불가임. 또 코드 공개 여부도 본문에서 확인 불가임.

**누리랩 연구와의 연결**

- world model을 테스트 때 planning에 쓰지 않고 학습 때 policy 행동을 평가하는 critic의 감독 신호로만 쓴 사례임. world model 기반 VLA 학습과 test-time optimization 연구에서 비교 대상이 됨.
- 상태와 행동만으로 행동 결과를 예측하는 고정 critic은 실행 중 잘못된 행동을 미리 걸러 내는 failure detection 신호로 바꿔 볼 수 있음.

*대표 그림: 측정 결과가 아니라 방법 구조를 그린 그림임. 위쪽은 고정된 action-conditioned video model이 demonstration 행동과 대체 행동의 미래를 예측하고, 이를 각각 시점 무관 결과 벡터 e+, e-로 바꾸는 과정임. 아래쪽은 Consequence Critic이 policy가 낸 행동의 결과 q를 평가해 그 gradient를 policy의 학습 가능한 층으로 돌려보내는 과정임.*

---

### 3. Agentic Hill Climbing: Test-Time Policy Optimization for Robot Learning (81점)

[arXiv](https://arxiv.org/abs/2612.05579) · [PDF](https://arxiv.org/pdf/2612.05579) · [alphaXiv](https://www.alphaxiv.org/abs/2612.05579)

- **저자**: Wenxuan Yuan, Haoyu Wang, Yiming Yang, Xiaohang Tang, Zhuo Sun, Xiaoyuan Cheng
- **분야**: VLA · robotics relevance 9/10 · 1차 스크리닝 78점
- **읽은 원문**: PDF 전문

> 범용 LLM agent가 시뮬레이터 안에서 로봇 policy의 실패 구간 하나만 고쳐 성공 rollout을 만들고, 이 rollout으로 policy를 RL 학습시킴. 배포 때는 agent 없이 policy만 돌리며, 영상과 행동을 함께 예측하는 world-action model인 Fast-WAM의 LIBERO-Plus 성공률이 66.4%에서 89.4%로 오름.

**무슨 문제인가**

π0.5 같은 사전학습 robot policy는 물체에 다가가고도 잡기에 실패하는 식으로 배포 중에 자주 실패함. RL post-training은 policy가 이미 뽑는 행동만 다시 가중하므로, 성공 행동이 거의 샘플링되지 않으면 reward 신호를 얻지 못함. 범용 agent가 매 step 로봇을 직접 제어하면 외부 지식을 쓸 수 있지만 실시간 제어가 어려워짐. 저자들은 agent의 지식을 policy 가중치 안으로 옮겨서 배포 때는 policy 혼자 실시간으로 동작하게 하는 방법을 묻고 있음.

**어떻게 푸나**

Agentic TTPO(Agentic Test-Time Policy Optimization)는 test 과제 자체에서 경험 수집, 시뮬레이터 안 탐색, 학습을 한 round로 반복함. 먼저 agent가 benchmark의 장면 자산과 controller를 재사용해 reset, 실행, prefix 재생, 판정 기능을 갖춘 시뮬레이터 인터페이스를 직접 만듦. 현재 policy가 실패한 rollout마다 agent는 과제 지시, 샘플 frame, 상태와 행동 요약을 입력으로 받고 처음 결정적 오류가 난 지점을 진단함. agent는 실패 직전까지의 prefix를 그대로 재생한 뒤 32 step짜리 action chunk 하나만 고쳐 넣고, 나머지는 policy가 이어서 실행하게 함. 결과가 실패면 실행 결과를 다시 agent에게 주고 최대 J번까지 고침. 성공 여부는 agent가 만든 이진 판정 함수(agentic rubric)가 매기며, 이 판정은 시뮬레이션에서 benchmark 자체 성공 신호와 모든 검증 rollout에서 일치했음. 출력은 판정을 통과한 rollout이고, 같은 판정으로 Flow-GRPO(flow matching policy용 group-relative RL)를 돌려 policy를 갱신함. 이때 이전 round policy와의 KL 항으로 망각을 줄임. 실로봇에서는 agent가 카메라 영상과 관절 상태로 그리퍼와 물체만 담은 국소 MuJoCo 접촉 시뮬레이션을 만들어 수정 구간을 검사함. 고른 수정은 로봇에서 실행하고, 성공 여부는 사람 조작자가 판정함.

**결과**

- LIBERO-Plus(LIBERO 조작 과제에 카메라 시점, 조명, 초기 자세 등 교란을 넣은 robustness benchmark) 전체 성공률이 Fast-WAM 기준 66.4%에서 89.4%로 오름. 같은 base에 전문가 demonstration 15,874개로 SFT한 경우는 78.1%임. π0.5에서 시작하면 LIBERO-Plus 성공률이 85.1%에서 91.3%로 오름. π0.5 기준 RoboCasa(주방 조작 24과제)는 61.5%에서 74.0%, RoboTwin 2.0(양팔 50과제, 무작위 설정)은 49.5%에서 56.5%임.
- 실패 rollout 65개를 대상으로 탐색 깊이 J를 1에서 16으로 늘리면 agent 8종 모두 성공률이 5.0에서 11.5퍼센트포인트 오름. 가장 강한 agent는 89.5%에서 94.5%로 오르고 J=8에서 더 오르지 않음.
- chunk 하나만 고치는 방식은 agent가 나머지를 전부 제어하는 takeover와 성공률 차이가 세 benchmark 모두 3.5퍼센트포인트 이내임. takeover는 시간이 1.5에서 5.3배, API 비용이 1.4에서 6.5배 듦. LIBERO demo 33개에 takeover 궤적 49개를 더해 학습하면 LIBERO-Plus 3 seed 평균 성공률이 40.7%로, LIBERO-Plus demo 200개를 더한 81.3%보다 낮음. seed별 성공률은 20%에서 66%까지 달라짐.
- 실로봇(NexArm 팔, 상자, 회전 뚜껑, 서랍 과제 6개)에서 실패 70건 중 agent 수정 후 성공한 30건으로 1 round 학습함. 같은 30개 초기 배치에서 갱신된 policy는 20/30 성공하고, continued SFT는 4/30 성공함. 성공에서 실패로 바뀐 경우는 없음.

**한계**

시뮬레이션 실험은 학습과 평가가 같은 초기 조건 집합을 쓰며, 처음 보는 배치로의 일반화는 측정하지 않음. 실로봇 평가도 수정에 성공한 30개 배치에서만 했고, 수정 실행과 성공 판정에 사람 조작자가 들어감. round를 거듭하면 agent 탐색 성공률은 계속 오르지만 policy 단독 성공률은 포화하고, KL 항을 빼면 76.5%까지 올랐다가 71.5%로 내려감. 코드 공개 여부는 본문에서 확인 불가함.

**누리랩 연구와의 연결**

- 실패 rollout에서 처음 결정적 오류 지점을 진단하고 그 구간만 고쳐 policy가 이어서 성공하게 하는 구조라, failure detection·recovery 연구와 VLA test-time optimization 연구의 비교 대상으로 바로 쓸 수 있음.
- 실로봇에서 국소 MuJoCo 접촉 시뮬레이션으로 수정 후보를 검사한 방식은 world model 대신 agent가 만든 시뮬레이터로 counterfactual 행동을 평가하는 사례임.

*대표 그림: 측정 결과가 아니라 방법 구조를 그린 개념도임. 왼쪽은 기존 두 방식과의 비교표, 가운데는 실로봇 실패 rollout을 prefix, edit, resume 순서로 고쳐 배포하는 과정, 오른쪽은 LIBERO-Plus 66%에서 90%, RoboCasa 61%에서 74% 성공률과 실로봇 과제 사진임.*

---

### 4. Pass-Critic: A Phase-Semantic Critic with Online-to-Offline Memory for Deployed Vision-Language-Action Policies (80점)

[arXiv](https://arxiv.org/abs/2612.05317) · [PDF](https://arxiv.org/pdf/2612.05317) · [alphaXiv](https://www.alphaxiv.org/abs/2612.05317) · [코드](https://github.com/dreamkeeperhu/Pass-Critic)

- **저자**: Jianheng Hu, Yunpeng Zhang, Dongfang Xu, Dalong Du, Shuai Shen, Yang Li
- **분야**: VLA · robotics relevance 9/10 · 1차 스크리닝 84점
- **학회**: AAAI 2027 채택 · 근거: comments에 "Accepted at AAAI 2027. Extended version with technical appendix. 29 pages"
- **읽은 원문**: PDF 전문

> VLA policy가 뽑은 후보 action chunk들을 점수 하나로 고르지 않고, 현재 작업 단계에 비춘 네 가지 판정으로 나눠 실행·보류·폐기·재추출을 정하게 함. RoboTwin 2.0 양팔 과제 10개에서 고정된 π0.5의 성공률을 43.5%에서 58.5%로 올림.

**무슨 문제인가**

π0.5 같은 VLA는 매 결정 시점에 action chunk 하나를 디코딩해 그대로 실행함. 그래서 단계에 맞지 않는 chunk 하나 때문에 긴 과제 전체가 실패할 수 있음. 추가 학습 없이 후보 chunk 여러 개를 뽑아 critic으로 고르는 test-time selection 방법(V-GPS, RoboMonkey, VLA-ATTC)이 있지만, 이들은 후보마다 점수 하나만 매김. 점수로는 아직 이른 행동, 이미 끝난 행동, 지금 막혀서 못 하는 행동을 구분하지 못하므로 기다릴지, 건너뛸지, 다시 뽑을지를 정할 수 없음. 또 판단을 에피소드마다 버리므로 같은 단계의 같은 실수가 다음 에피소드에서도 반복됨.

**어떻게 푸나**

먼저 LLM(Qwen3-4B)이 과제 설명으로부터 단계와 선후 관계를 담은 DAG(방향성 비순환 그래프)를 과제당 한 번 만듦. 매 결정 시점에 CLIP 특징 기반 MLP가 RGB 이미지로 완료된 단계를 추정하고, 선행 단계는 끝났지만 자신은 아직 안 끝난 단계 집합(frontier)을 구함. 고정된 π0.5는 frontier를 넣은 prompt로 기본 디코딩 1개(anchor)와 다른 noise로 뽑은 후보 7개를 만듦. Pass-Critic(Phase-semantic Critic)은 후보마다 목표 단계가 frontier 앞인지 뒤인지와 지금 실행 가능한지를 예측하는 작은 MLP임. 이 두 예측으로 후보를 Progressing(지금 할 일), Premature(아직 이른 단계), Redundant(이미 끝남), Infeasible(지금은 막힘)으로 판정함. Progressing 후보 중 critic의 rank 점수가 가장 높은 것이 보정된 margin 이상 anchor를 앞설 때만 anchor를 대체하고, 통과 후보가 없으면 가장 많이 나온 실패 판정에 맞는 지시를 prompt에 붙여 최대 2번 다시 뽑음. Dual Memory는 결정마다 단계, 판정, 실행 뒤 frontier 변화를 기록해 두었다가 같은 과제의 다음 에피소드에서 같은 단계일 때 꺼냄. 꺼낸 기록은 critic 입력에 더해지고, 후보를 뽑는 noise seed 묶음별 가중치를 다시 매기는 데에도 쓰임.

**결과**

- RoboTwin 2.0(양팔 조작 과제 10개, 방법마다 같은 episode 200개로 짝지어 비교)에서 성공률이 greedy 디코딩 43.5%에서 Pass-Critic 58.5%로 오름. 가장 강한 scalar 방식인 V-GPS+anchor는 52.5%이고, anchor 보호 없이 고르는 Random-of-K(28.0%)와 V-GPS softmax(42.0%)는 greedy보다 낮음.
- 같은 입력 표현과 acceptance 규칙에서 critic 출력 형식만 바꾸면 성공률이 scalar 점수 49.5%, 네 가지 판정 56.5%임. 판정에서 단계 관계를 빼면 49.0%로 내려감. 이는 이득이 anchor 대체를 거르는 acceptance 규칙이 아니라 단계 판단에서 온다는 저자 주장의 근거임.
- 다른 benchmark에서도 오름. LIBERO-10(시뮬레이션 장기 조작 과제 10개)은 93.0%에서 97.5%로 오름. CALVIN ABC→D(언어 지시 5개 연속 수행) 평균 완료 길이는 3.65에서 4.08로 오름. ManiSkill3(시뮬레이션에서 물체를 접시 위에 올리는 과제)에서는 SFT base가 55.0%에서 62.0%로, RL fine-tuned base가 80.0%에서 86.0%로 오름. RL fine-tuned base 결과는 VLA-ATTC(87.0%)보다 낮음.
- RoboTwin 1,000개 연속 에피소드에서 Dual Memory를 켜면 성공률이 59.0%에서 61.1%로 오르고 10개 과제 중 8개에서 개선됨. 기록의 단계·판정·결과 짝을 섞으면 59.1%로 이득이 사라짐.

**한계**

정량 평가는 모두 시뮬레이션이고, 실로봇은 양팔 복구 사례 2개를 정성적으로 보인 것뿐임. critic은 학습 과제에서 시뮬레이터로 후보를 실제 실행해 본 counterfactual 결과로 학습하므로 시뮬레이터가 없는 환경에서 학습 데이터를 어떻게 만들지는 다루지 않음. RoboTwin에서 후보 8개 중 성공하는 것이 하나도 없는 에피소드가 32.5%이고, frontier 추정 정확도(86.3% 완전 일치)와 같은 과제 안으로 한정된 memory도 제약임.

**누리랩 연구와의 연결**

- 후보 행동의 실패 원인을 너무 이른 행동, 이미 끝난 행동, 막힌 행동으로 나눠 각각 다른 복구로 연결하는 구조라 failure detection과 recovery 연구에서 비교 대상으로 쓸 수 있음. 판정 정확도를 시뮬레이터 상태로 따로 검증한 점(90.1%)도 참고할 만함.
- 환경의 성공 신호 없이 자기 판정과 frontier 변화만으로 기록을 쌓는 Dual Memory는 test-time optimization에 robot memory를 붙이는 설계의 구체 사례임.

*대표 그림: 전자레인지에 머그를 넣는 과제에서 문이 다시 닫힌 상황을 예로 든 개념도이며 측정 결과가 아니라 방법 구조를 그린 그림임. 위쪽 scalar critic은 세 후보에 0.79, 0.83, 0.81로 비슷한 점수를 주고 머그 놓기를 실행해 실패하며, 아래쪽 Pass-Critic은 문 열기를 Progressing(0.84)으로 판정해 실행하고 판정을 Dual Memory에 저장함.*

---

### 5. InSync: Aligning System 1 and System 2 in Agentic Robotics via Reinforcement Learning (80점)

[arXiv](https://arxiv.org/abs/2612.04415) · [PDF](https://arxiv.org/pdf/2612.04415) · [alphaXiv](https://www.alphaxiv.org/abs/2612.04415) (요약 있음)

- **저자**: Junwei Yu, Tsung-Han Wu, Zirui Wang, Fangzhou Zhao, Guanyou Li, Joseph E. Gonzalez, Adam Yala, David M. Chan 외 2명
- **분야**: Embodied AI · robotics relevance 9/10 · 1차 스크리닝 80점
- **읽은 원문**: PDF 전문

> VLM planner를 RL로 학습할 때, 로봇 상태와 어긋난 명령을 낸 turn만 골라 벌점을 주는 방식으로 planner가 실행 결과를 따라가게 만듦. 고정된 π0.5 위에서 RoboLab-120 성공률을 13.9%에서 30.3%로 올리고, 학습한 planner를 추가 학습 없이 Cosmos3-Nano-Policy 위에도 그대로 옮겨 씀.

**무슨 문제인가**

VLM planner(System 2)가 언어 명령을 내고 VLA 같은 low-level policy(System 1)가 실행하는 구조가 로봇 agent에서 널리 쓰임. 그런데 planner는 실행이 세계 상태를 어떻게 바꿨는지 자주 놓침. 이미 물체를 든 상태에서 다른 물체를 집으라고 하거나, 잡기에 실패했는데도 물체를 든 것처럼 다음 명령을 냄. 기존 RL은 episode 성공 여부 하나를 모든 turn에 똑같이 나눠 주므로, 성공한 rollout 속 잘못된 turn은 벌을 받지 않고 실패한 rollout에서는 어느 turn이 틀렸는지 알 수 없음.

**어떻게 푸나**

InSync는 low-level policy를 고정하고 VLM planner만 GRPO로 학습함. planner는 매 turn 과제 지시, 카메라 관측, 이전 turn 기록을 받아 언어 명령 여러 개를 출력함. 학습 중에만 쓰는 world-state verifier가 시뮬레이터 상태(물체 위치, gripper가 무엇을 쥐었는지, 문이 열렸는지)를 읽어 각 명령이 상태와 모순되는지 규칙으로 판정함. verifier는 학습된 모델이나 LLM judge를 쓰지 않음. rollout의 reward는 성공 여부에서 모순 개수에 비례한 벌점을 빼고, 성공한 rollout은 하한값 아래로 내려가지 않게 함. 벌점은 모순을 만든 turn에만 나눠 주고 성공 신호는 모든 turn에 고르게 나눠 주므로, 성공한 rollout 안에서도 틀린 turn만 음의 advantage를 받음. 추론 때는 verifier와 시뮬레이터 상태 없이 planner만 씀.

**결과**

- EB-ALFRED(정해진 symbolic skill을 조합해 집안일을 하는 benchmark)의 검증 300 episode에서 Qwen3.5-4B planner 성공률을 잼. GRPO 72.7%, GiGPO(상태 기준 step-level advantage를 쓰는 agentic RL) 79.7%, InSync 83.7%임. 실행된 명령 중 모순 비율은 GRPO의 7.65%에서 InSync의 2.18%로 내림.
- 같은 설정의 ablation에서 벌점을 episode reward에만 더하면 성공률 75.7%, 모순 비율 7.85%로 거의 그대로임. 벌점을 해당 turn에 배정해야 83.7%와 2.18%가 됨.
- RoboLab-120(시뮬레이션 조작 과제 120개, 모호한 지시 사용)에서 고정된 π0.5 위 성공률이 zero-shot planner 13.9%, GRPO 25.6%, InSync 30.3%임. 학습은 23개 과제로만 했고, 나머지 97개 과제에서는 GRPO 23.0%, InSync 27.1%임.
- π0.5로 학습한 planner를 추가 학습 없이 Cosmos3-Nano-Policy(world action model)에 붙이면 성공률이 policy 단독 20.6%에서 35.8%로 오름. GRPO planner는 30.8%, Cosmos3 자체 8B reasoner는 28.6%이고, 모순 비율은 GRPO 12.2% 대 InSync 4.3%임.

**한계**

모든 실험이 시뮬레이션이고 실로봇 결과는 없음. verifier는 시뮬레이터의 정확한 상태와 미리 정한 오류 유형에 기대므로, 모호한 지시에서 엉뚱한 물체를 고르는 것처럼 규칙에 없는 실수는 따로 벌받지 않음. LIBERO-PRO(LIBERO 과제에 위치·지시 변형을 준 benchmark) 전이에서는 학습된 planner들의 성공률이 25.5%에서 27.9% 사이로 서로 차이가 작음.

**누리랩 연구와의 연결**

- 상태 모순을 turn 단위로 찾아 벌점을 주는 구조는 failure detection을 학습 신호로 바꾸는 방법임. 실패한 grasp 뒤 계획을 고치는 failure recovery와 VLA 위 planner 연구에 바로 비교 대상이 됨.
- 시뮬레이터 상태 대신 scene graph나 object-centric 표현에서 같은 규칙 검사를 하면 privileged state 없이 실환경 학습으로 넓힐 수 있는지 확인해 볼 만함.

*대표 그림: 위쪽은 VLM planner가 명령을 내고 low-level policy가 실행한 뒤 turn마다 피드백이 planner로 돌아가는 구조를 그린 개념도임. 아래쪽 막대그래프는 base planner 대비 성공률로, EB-ALFRED 63.3%에서 83.7%, RoboLab-120 π0.5 13.9%에서 30.3%, Cosmos3-Nano-Policy 전이 20.6%에서 35.8%를 보여 줌.*

---

### 6. CLoSe-WAM: Closed-Loop Self-Correction for World-Action Driving Models (78점)

[arXiv](https://arxiv.org/abs/2612.05381) · [PDF](https://arxiv.org/pdf/2612.05381) · [alphaXiv](https://www.alphaxiv.org/abs/2612.05381)

- **저자**: Fengcheng Yu, Dhruv Parikh, Thang Vu, Maulik Bhatt, Yu Zeng, Junjie Ye, Igor Vasiljevic, Rowan Thomas McAllister 외 3명
- **분야**: World Model · robotics relevance 7/10 · 1차 스크리닝 78점
- **학회**: ICRA·IROS·RA-L 계열 양식 (추정) · 근거: IEEE 2단 양식, 9쪽
- **읽은 원문**: PDF 전문

> 주행 영상과 궤적을 함께 생성하는 driving world-action model을, 스스로 운전하다 벗어난 상태의 교사 복구 시연과 사건 유무만 다른 장면 쌍으로 학습시키고 배포 때 회전 부족을 보정함. NavSafe에서 16B 모델의 driving score가 base 50.1에서 75.8로 오름.

**무슨 문제인가**

driving world-action model(WAM)은 짧은 관측 이력에서 앞으로의 주행 계획(waypoint)과 미래 영상을 함께 생성하는 모델임. 사람 주행 로그로만 학습하면 모델이 낸 계획과 상관없이 다음 관측이 로그에서 오므로, 자기 계획의 결과를 한 번도 보지 못함. 그래서 직접 운전하다 로그 경로에서 벗어나면 그 상태에서 돌아오는 시연이 없음. 앞차가 브레이크를 밟은 로그는 앞차가 계속 갔을 때의 운전을 보여 주지 않으므로, 모델이 도로 모양만 보고 감속을 배울 수 있음. 배포 때는 tracking controller가 요청된 회전의 일부만 수행해 커브 바깥으로 밀리는 문제도 있음.

**어떻게 푸나**

CLoSe-WAM(Closed-Loop Self-Correction WAM)은 학습 때의 slow loop와 배포 때의 fast loop로 나뉨. slow loop 1단계에서는 실제 로그로 재구성한 시뮬레이터에서 WAM이 1~3초 운전한 뒤 privileged teacher가 넘겨받음. teacher는 로그 경로와 속도를 아는 rule-based planner(pure pursuit)이고, 로그 쪽으로 돌아가는 경로를 운전함. 이 경로의 앞 4초 waypoint와 그 경로를 따라 렌더링한 카메라 영상이 함께 정답이 되어, plan과 미래 영상 둘 다 flow-matching loss로 학습함. 2단계에서는 같은 장면에서 차량 하나의 행동만 바꾼 두 주행을 만듦(앞차 정지, 끼어들기, 길가 차량 출발과 그렇지 않은 쌍둥이 장면). teacher가 두 장면에서 각각 보인 반응을 같은 시뮬레이션 시각끼리 짝지어 학습시켜, 사건이 있을 때만 감속하도록 함. fast loop는 직전 구간들에서 요청한 회전각과 실제 heading 변화를 최소제곱으로 비교해 회전 달성 비율 g를 추정함. 다음 계획의 횡방향 좌표에 1/g(1 이상 2.5 이하로 제한)를 곱해 controller에 보내며, 재학습이나 controller 모델이 필요 없음.

**결과**

- NavSafe(실제 로그를 재구성한 시뮬레이터에서 28가지 사건 유형의 280개 closed-loop 시나리오) 3 seed 평균 driving score가 16B에서 75.8, 4B에서 71.0임. base WAM 대비 각각 25.7, 27.3점 오름. 비교 방법 중 가장 높은 것은 SimScale 합성 데이터(로그 궤적 주변을 교란해 미리 만든 데이터)로 학습한 trajectory scoring 기반 planner GTRS-Dense-V2-99로, 73.5임.
- 4B 1단계 학습 데이터 비교에서 WAM이 직접 도달한 상태의 복구 시연은 driving score를 43.7에서 55.5로 올림. teacher만 운전한 episode(42.6)나 WAM과 무관하게 미리 만든 SimScale 복구 데이터 8배 분량(41.7)은 base 수준에 머묾. 영상 정답을 빼면 52.5로 내림.
- 앞차 사건이 일어나는 NavSafe 세트에서 driving score가 사건 데이터 없이 44.8, 쌍둥이 장면 없이 45.3, 쌍으로 학습하면 53.0임. 쌍둥이 장면 없이 학습한 모델은 앞차가 계속 가는 경우의 34%에서 teacher보다 4초간 5m 넘게 덜 가는 계획을 냄(쌍 학습은 2%).
- 실행 보정(fast loop)을 켜면 계획 회전 대비 실제 회전의 중앙값이 52%에서 93%로 오르고, 주행 가능 영역 이탈로 끝난 주행이 108회에서 49회로 줄어듦. 재학습 없이 다른 driving WAM인 SimWAM에 붙이면 driving score가 55.6에서 69.8로 오름.

**한계**

모든 실험이 재구성 시뮬레이터와 생성형 시뮬레이터 안에서 이루어졌고 실차 주행 결과는 없음. NavSafe 주 결과표만 3 seed 평균이고, base WAM, ablation, Navhard-CL(생성형 영상 시뮬레이터 기반 closed-loop 평가) 결과는 seed 하나로 잰 값임. teacher가 로그 경로와 다른 차량의 실제 상태를 아는 rule-based planner라는 가정에 기대며, 재구성 화질 때문에 episode가 7~9.5초로 짧음. 원문에 코드 공개 주소가 없음.

**누리랩 연구와의 연결**

- 모델이 스스로 벗어난 상태에서 teacher 복구를 받는 방식은 VLA의 failure recovery 데이터 수집에 그대로 옮길 수 있음. 복구 데이터가 policy 자신의 상태에서 나와야 효과가 있다는 ablation은 비교 기준으로 쓸 수 있음.
- 사건만 다른 쌍둥이 장면으로 causal confusion을 줄이는 counterfactual 학습과, 명령 대비 실제 움직임으로 계획을 보정하는 실행 보정은 조작 policy의 counterfactual reasoning과 test-time 보정 연구에 연결됨.

*대표 그림: 측정 결과가 아니라 방법 구조를 그린 그림임. 왼쪽은 WAM이 운전하다 teacher가 넘겨받는 복구 시연, 앞차 정지 장면과 쌍둥이 장면, plan과 미래 영상의 공동 학습을 보이고, 오른쪽은 요청 회전과 측정 회전으로 g를 구해 다음 계획의 횡방향 좌표를 1/g배 키우는 배포 단계 보정을 보임.*

---

### 7. LangSteer: Inference-Time Steering of Generative Policies with Language-Derived Value Maps (76점)

[arXiv](https://arxiv.org/abs/2612.04646) · [PDF](https://arxiv.org/pdf/2612.04646) · [alphaXiv](https://www.alphaxiv.org/abs/2612.04646) · [코드](https://github.com/MIT-CLEAR-Lab/LangSteer)

- **저자**: Michal Lewkowicz, Aryan Naveen, Nick Walker, Nicholas Roy, Andreea Bobu
- **분야**: Manipulation · robotics relevance 9/10 · 1차 스크리닝 74점
- **학회**: ICRA·IROS·RA-L 계열 양식 (추정) · 근거: IEEE 2단 양식, 9쪽
- **읽은 원문**: PDF 전문

> VLM이 지시문을 3D 공간의 value map으로 바꾸고, 그 gradient로 고정된 diffusion policy의 denoising을 조정해 재학습 없이 지시문 표현 변화에 강해지게 함. CALVIN에서 장면을 봐야 풀리는 생략형 지시문의 성공률을 16.3%에서 74.0%로 올림.

**무슨 문제인가**

language-conditioned diffusion policy와 VLA는 지시문 해석과 동작 생성을 한 모델의 같은 가중치로 처리함. 그래서 학습 때 보지 못한 표현(동의어, 어순 변경, 군더더기 추가, 장면을 봐야 알 수 있는 생략)이 들어오면 성공률이 예측하기 어렵게 내려감. 이를 고치려면 언어 주석이 달린 demonstration을 더 모아 재학습해야 하는데, 표현과 장면 조합이 너무 많아 감당하기 어려움. 한편 VoxPoser처럼 언어를 외부 공간 표현으로 바꾸는 방법은 표현 변화에 강하지만 planner나 scripted primitive로 움직여서 학습된 policy의 접촉 많은 동작을 쓰지 못함.

**어떻게 푸나**

LangSteer는 policy 가중치를 고정하고 지시문 해석을 외부 VLM(composer, GPT-5.4-mini)에 맡김. composer는 지시문, 장면 RGB 사진, 이름이 붙은 물체별 3D bounding box를 입력으로 받아 짧은 Python 프로그램을 씀. 이 프로그램을 실행하면 다가갈 영역을 표시한 affordance map, 피할 영역을 표시한 avoidance map, 목표 end-effector 자세(rotation target)가 나옴. 두 map을 합쳐 3D 공간의 위치 cost를 만들고, 자세는 현재 예측 자세에서 목표 자세 쪽으로 조금씩 옮긴 중간 목표와의 차이를 cost로 둠. denoising 각 단계에서 Tweedie 공식으로 깨끗한 trajectory를 미리 추정하고, 그 trajectory의 cost gradient를 classifier guidance로 noise 예측에 더함. 선택적으로 policy에 넣는 지시문을 동작과 물체 종류만 남긴 짧은 문장으로 줄이는 instruction distillation을 씀. 여러 단계 과제는 composer가 grasp, place 같은 stage로 나누고, end-effector가 앞 stage의 map 목표 근처에 닿으면 다음 stage map을 새로 만듦.

**결과**

- CALVIN(탁상 조작 과제 34개 모음)에서 지시문을 네 방식으로 바꿔 시험함. 3D Diffuser Actor(3DDA, 3D point cloud 기반 diffusion policy)에 LangSteer를 붙이면 원 지시문 성공률 77.2%와의 차이가 네 변형 모두 약 3퍼센트포인트 이내임. VLA인 π0.5에 붙여도 원 지시문 대비 차이가 3.1퍼센트포인트 이내라고 저자가 보고함.
- 같은 3DDA에서 장면을 봐야 대상이 정해지는 생략형 지시문의 성공률은 steering 없는 base가 16.3%, LangSteer가 74.0%임. 원 지시문에서는 base 65.8%, distillation 없이 steering만 붙이면 80.9%, LangSteer 77.2%임.
- Isaac Sim 과제 6개에서 keypoint 기반 언어 steering 방법 VLS와 비교함. 다른 도구 배치를 보고 회전 자세를 정해야 하는 조건에서 LangSteer 10/10, VLS 0/10임. 켜진 화구 위를 피해 가는 과제에서 LangSteer 39/40, VLS 16/40임. 6개 과제 전체 성공률은 91% 대 46%임.
- 실제 Franka 로봇 과제 2개에서 각 20회 시험함. 빈 그릇에 머그 넣기 성공이 7/20에서 16/20으로, 공구 정렬이 10/20에서 18/20으로 오름. 올바른 실행 방식 선택은 두 과제 모두 10/20에서 20/20으로 오름.

**한계**

policy가 학습 때 이미 가진 실행 방식 중에서만 고를 수 있고, 학습에 없던 동작은 만들지 못함. stage 전환은 grasp 여부와 거리 기준의 휴리스틱이고, bounding box 오류나 VLM 코드 오류가 그대로 실행 방식 선택 오류로 이어짐. CALVIN 결과는 이 실험용으로 다시 학습한 checkpoint 기준이며, 실로봇 정량 실험은 과제 2개, 비교 대상은 steering 없는 3DDA뿐임.

**누리랩 연구와의 연결**

- 고정된 VLA나 diffusion policy를 test-time에 장면 기반 cost로 조정하는 사례임. 실패 원인을 지시문 해석과 동작 실행으로 나누어 볼 수 있어 failure diagnosis와 recovery 연구의 비교 대상으로 쓸 수 있음.
- value map이 물체 bounding box 위에 코드로 만들어지므로 scene graph나 object-centric 3D 표현을 steering 신호로 바꾸는 연구와 바로 이어짐.

*대표 그림: 실제 Franka 로봇이 '캐비닛이 꽉 찼으니 와인잔을 치워 줘, 꽃병 조심해'라는 요청을 받은 장면과, LangSteer가 만든 세 가지 신호를 함께 보여 주는 그림임. 그리퍼 위의 목표 자세 축(V_r), point cloud 위 와인 거치대 쪽 초록 affordance 영역(V+), 꽃병 둘레의 빨간 avoidance 영역(V-)이 보이며 수치 결과는 없음.*

---

### 8. SeeingTouch: Grounding Touch in Vision for Contact-Rich Manipulation (76점)

[arXiv](https://arxiv.org/abs/2612.06044) · [PDF](https://arxiv.org/pdf/2612.06044) · [alphaXiv](https://www.alphaxiv.org/abs/2612.06044) · [프로젝트 페이지](https://seeingtouch.github.io)

- **저자**: Zhiyuan Zhang, Md Rakibul Islam Prince, Katherine Pesetski, Davood Soleymanzadeh, Bihao Zhang, Jiuzhou Lei, Yicong Wang, Parth Yadav 외 6명
- **분야**: Manipulation · robotics relevance 9/10 · 1차 스크리닝 74점
- **학회**: ICRA·IROS·RA-L 계열 양식 (추정) · 근거: IEEE 2단 양식, 9쪽
- **읽은 원문**: PDF 전문

> 촉각 센서 신호를 그리퍼에 단 작은 RGB LED 판에 색으로 띄워, 카메라만 쓰는 policy가 촉각을 영상으로 보게 함. 실로봇 접촉 과제 6개 평균 성공률이 가장 강한 촉각 encoder baseline의 49.2%에서 68.3%로 오름.

**무슨 문제인가**

접촉이 많은 조작에서는 접촉 부위가 그리퍼와 물체에 가려 카메라로 잘 보이지 않으므로 촉각 센서가 필요함. 기존 방법은 촉각 전용 encoder의 feature를 영상 feature와 합치는 방식이라 policy가 특정 센서의 신호 형식에 묶임. T3, Sparsh, AnyTouch2 같은 촉각 foundation model이 여러 센서를 아우르려 하지만, 이 경우에도 촉각은 별도 encoder를 거쳐 policy에 들어감. 그래서 배포할 때 parameter가 크게 늘고, 학습에 쓰지 않은 센서로 바꾸면 성능이 낮아짐.

**어떻게 푸나**

SeeingTouch는 촉각을 policy의 추가 입력으로 넣지 않고 카메라가 보는 장면 안에 물리적으로 띄움. 센서마다 adapter가 측정값을 공통 접촉 지도(240×320, 학습 센서 DM-Tac의 배치를 따름)로 바꿈. 고정된 renderer가 이 지도를 13×9 LED 판에 파랑에서 빨강까지의 색으로 표시하고, 손목 카메라와 정면 카메라가 이를 장면의 일부로 찍음. policy는 ResNet-18 영상 encoder와 flow matching으로 action chunk를 내는 Transformer로, 입력은 RGB 영상 2장과 로봇 상태이고 촉각 encoder는 없음. SeeingTouch-WAM은 학습 중에만 action-conditioned world model을 붙임: 현재 영상 feature와 시연 action으로 0.5초 뒤 영상 feature를 예측하게 함. 예측한 손목 영상 feature는 0.5초 뒤 촉각 측정값을 encode한 latent와 contrastive loss로 맞춤. 이 latent를 만드는 촉각 VAE는 DM-Tac 측정값으로 미리 학습해 고정해 둠. 추론 때 이 보조 모듈은 모두 버림. 다른 센서로 바꿀 때는 adapter만 교체하고 policy는 다시 학습하지 않음.

**결과**

- 실로봇 접촉 과제 6개(peg 끼우기, 3구 전원 어댑터 꽂기, 탄성 클립 빼기, 기어 조립, 2구 플러그 꽂기, USB 꽂기)에서 과제당 20회 시험함. 6개 과제 평균 성공률은 SeeingTouch 52.5%, SeeingTouch-WAM 68.3%, AnyTouch2 49.2%, 영상만 쓰는 policy 38.3%임.
- SeeingTouch-WAM과 AnyTouch2의 차이는 19.2퍼센트포인트(p = 0.002)임. 배포 parameter는 14.9M 대 102.6M이고, action chunk당 추론 시간은 8.0ms 대 17.8ms임.
- DM-Tac으로만 학습한 policy를 처음 보는 센서 2개(GelSight Mini, FlexiTac)에 fine-tuning 없이 씀. 기어·peg 과제의 평균 성공률은 SeeingTouch-WAM 65.0%, SeeingTouch 56.3%, 촉각 encoder baseline들 7.5~21.3%임.
- 기어·peg 과제에서 같은 색 지도를 영상 고정 위치에 디지털로 덧씌운 policy는 55.0%, 물리 LED 판을 쓰는 SeeingTouch는 75.0%임. 두 policy 모두 WAM 학습은 쓰지 않음. 촉각 없이 WAM 학습만 더한 영상 policy도 45.0%에서 67.5%로 오름.

**한계**

디지털 덧씌우기와 물리 LED 판의 비교는 시연 데이터가 다르고 시험이 짝지어지지 않아, 저자도 물리적 표시 자체의 효과는 분리하지 못했다고 밝힘. 촉각 없이 WAM만 더해도 성공률이 크게 오르므로, 성능 향상 중 얼마가 LED 표시에서 오는지는 불분명함. 과제별 policy를 과제당 시연 45개와 seed 하나로 학습했고, 실험은 로봇 한 대와 과제 6개에 그침.

**누리랩 연구와의 연결**

- 촉각을 별도 encoder 없이 영상 채널로 넣는 방식이라, 영상만 받는 기존 VLA에 촉각을 붙이는 간단한 방법으로 manipulation 실험에서 비교해 볼 수 있음.
- 학습 때만 쓰는 action-conditioned world model 보조 loss로 성공률이 오르고, 0.33초 뒤 접촉 여부를 더 잘 맞히는 feature가 생김. 이 결과는 접촉 단계의 failure detection용 표현을 world model 보조 loss로 얻는 연구의 근거가 됨.

*대표 그림: 위쪽은 학습 센서 DM-Tac과 처음 보는 센서 GelSight Mini, FlexiTac 각각의 손목 카메라 영상과 촉각 신호이고, 그리퍼의 LED 판에 접촉 패턴이 켜진 모습이 보임. 아래 막대그래프는 6개 과제 평균 성공률(SeeingTouch-WAM 68.3%가 가장 높음)과 센서별 기어·peg 평균 성공률을 방법별로 비교함.*

---

### 9. Aligning Imagination to Action: Self-Imagination Post-Training for World Action Models (76점)

[arXiv](https://arxiv.org/abs/2612.06153) · [PDF](https://arxiv.org/pdf/2612.06153) · [alphaXiv](https://www.alphaxiv.org/abs/2612.06153) · [프로젝트 페이지](https://bofangjia.github.io/SIP/) · [코드](https://github.com/BofangJia/SIP)

- **저자**: Bofang Jia, Xinyang Song, Runxu He, Wei Xiao, Fengyin Ke, Haichao Liu, Qi Zhang, Bairan Zhang 외 10명
- **분야**: World Model · robotics relevance 9/10 · 1차 스크리닝 74점
- **읽은 원문**: PDF 전문

> world model이 상상한 미래에서 action expert가 행동을 뽑는 World Action Model을, 성공한 rollout에서 스스로 상상했던 미래로 다시 학습시켜 개선함. 실로봇 과제 4개에서 기존 WAM 중 하나인 Long-WAM의 평균 성공률이 63.75%에서 85.00%로 오름.

**무슨 문제인가**

World Action Model(WAM)은 world model이 앞으로의 장면을 영상으로 상상하고, inverse dynamics action expert가 그 상상에서 행동을 뽑는 구조의 robot policy임. 행동이 상상한 미래에서만 나오므로 world model은 action expert가 실제로 실행할 수 있는 미래를 상상해야 함. 기존 학습과 post-training은 world model을 실제로 기록된 관측에 맞추도록 학습시킴. 이 방식은 상상을 기록과 비슷하게 만들 뿐이고, 그 상상으로 action expert가 과제를 끝낼 수 있는지는 알려 주지 않음.

**어떻게 푸나**

SIP(Self-Imagination Post-Training)는 policy를 배포해 rollout을 모으고, rollout마다 성공·실패 label 하나만 붙임. rollout에는 각 결정 시점의 입력(관측, 로봇 상태, 지시문)과 그때 world model이 상상한 미래 latent를 저장함. 성공한 rollout에서 상상한 미래만 골라 학습 target으로 쓰고, 기록된 실제 관측은 target으로 쓰지 않음. 과제마다 성공 rollout의 총 가중치를 같게 하고, 한 rollout 안에서는 결정 시점 수로 나눠 가중치를 줌. world model은 사전학습 때와 같은 flow-matching loss로 이 target을 맞추며, LoRA adapter만 학습하고 action expert는 고정함. 이 과정을 여러 round 반복하며, 저자는 이 갱신이 상상한 미래들의 성공 확률 분산만큼 기대 성공률을 올린다는 식을 유도함.

**결과**

- LIBERO-Plus(LIBERO 40개 과제를 카메라 시점, 조명, 배경, 센서 noise 등 7가지 교란으로 바꾼 10,030개 변형)에서 zero-shot으로 평가함. SIP는 표준 LIBERO 과제로만 post-training함. 기존 WAM 3종의 전체 성공률이 FastWAM-IDM 76.08%에서 80.15%로, EasyWAM 75.47%에서 80.67%로, GlanceWAM 77.42%에서 78.46%로 오름.
- FastWAM-IDM으로 같은 rollout을 한 round 학습할 때 target만 바꿔 비교함. 기록된 관측을 맞추면 LIBERO-Plus 성공률이 76.08%에서 68.49%로 내려가고, 상상한 미래를 맞추면 77.32%로 오름. 12 round 기준으로 성공 label 없이 모든 rollout을 쓰면 78.99%, 성공 rollout만 쓰면 80.15%임.
- SIP는 상상한 미래의 다양성을 base model의 0.34배로 줄임. 학습 없이 sampling temperature만 낮춰 같은 다양성에 맞추면 LIBERO-Plus 성공률이 65.78%로 내려가므로, 다양성 감소만으로는 개선이 설명되지 않음.
- 실제 양팔 로봇(AgileX PiPER)의 과제 4개에서 과제당 rollout 20개로 한 round만 post-training함. 과제당 20회 평가에서 Long-WAM 평균 성공률이 표준 조건 63.75%에서 85.00%, 처음 보는 물체 조건 47.50%에서 71.25%로 오름. 같은 데이터로 fine-tuning한 π0.5는 표준 조건 75.00%임.

**한계**

성공 rollout이 하나도 없는 과제는 학습 target이 없어 개선되지 않음: FastWAM-IDM은 실로봇 과제 2개에서 SIP 전후 모두 0%임. LIBERO와 RoboTwin 2.0(양팔 조작 과제 50개 시뮬레이션 benchmark)은 base model 성공률이 이미 높아 평균 상승폭이 1.7퍼센트포인트 이하임. 적용 대상은 상상한 미래에서 inverse dynamics model(IDM)로 행동을 뽑는 WAM으로 한정되고, 실로봇은 과제 4개에 과제당 20회 평가임.

**누리랩 연구와의 연결**

- world model을 관측 재현 정확도가 아니라 policy가 실행할 수 있는지로 평가하고 학습시키는 방식임. world model 기반 VLA를 배포 후 성공·실패 label만으로 고치는 test-time 또는 post-deployment 개선 연구의 비교 대상이 됨.
- 실패 rollout에서 상상한 미래와 성공 rollout에서 상상한 미래의 차이를 보면 failure detection 신호로 쓸 수 있는지 확인할 수 있음. 실로봇 수건 접기 과제(Fold Towel)에서 Long-WAM이 어긋난 접기를 상상하고 실패한 사례처럼, 실패가 상상 단계에서 이미 드러나는 경우가 있음.

*대표 그림: 측정 결과가 아니라 방법 구조를 그린 그림임. 위쪽은 world model이 관측에서 미래 장면을 상상하고 고정된 action expert가 그 장면으로 행동을 고르는 흐름이고, 아래쪽은 행동 전에 상상한 장면과 실행 뒤 기록된 장면이 서로 다름을 보여 줌. SIP는 성공한 rollout에서 상상한 장면 쪽으로 world model을 맞추고, 기존 방법은 기록된 장면 쪽으로 맞춤.*

---

### 10. Act with Sight, Verify by Touch: Adapting VLAs to Object Insertion via Tactile Memory Retrieval (75점)

[arXiv](https://arxiv.org/abs/2612.05625) · [PDF](https://arxiv.org/pdf/2612.05625) · [alphaXiv](https://www.alphaxiv.org/abs/2612.05625)

- **저자**: Takuma Tsukakoshi, Yang-Sen Lin, Toshihiko Fukushima, Masashi Hamaya, Mai Nishimura
- **분야**: VLA · robotics relevance 9/10 · 1차 스크리닝 76점
- **학회**: ICRA·IROS·RA-L 계열 양식 (추정) · 근거: IEEE 2단 양식, 8쪽
- **읽은 원문**: PDF 전문

> VLA가 뽑은 후보 행동 여러 개를 촉각 기억과 대조해 하나를 고르는 방식으로, policy에 촉각 입력을 넣지 않고도 삽입 성공률을 높임. 실로봇 peg 삽입에서 시연에 없던 별 모양 peg의 성공률이 18.8%에서 75.0%로 오름.

**무슨 문제인가**

π0.5 같은 VLA는 이미지와 언어만 입력으로 받으므로 peg 삽입처럼 힘과 촉각으로 판단해야 하는 과제에 약함. 촉각을 policy 입력에 새로 넣으면 사전학습된 행동이 흐트러질 수 있다고 앞선 연구들이 보고함. 실제 접촉 시연은 수십 개뿐이라 fine-tuning만으로는 mm 단위의 정렬·기울기 보정 동작을 policy가 안정적으로 고르게 만들기 어려움. 저자들은 이런 보정 동작이 VLA 행동 분포의 꼬리 쪽에 있어 드물게만 샘플된다고 가정함.

**어떻게 푸나**

TACMI(Tactile Memory for Inspecting VLA Actions)는 VLA 밖에 두는 test-time verifier임. 먼저 같은 시연 데이터로 π0.5를 LoRA로 fine-tuning하고, 별도로 촉각 encoder MAT3(가려진 token을 맞히도록 학습한 Transformer)를 학습함. 시연의 접촉 구간을 15 step 창으로 잘라 3×3 촉각 배열, 손목 force/torque, 팔 자세를 256차원 embedding으로 만들어 tactile memory에 저장함. 추론 때는 같은 지시문을 8가지로 바꿔 써서 VLA에서 후보 action chunk 8개를 뽑음. 각 후보의 첫 목표 자세를 현재 촉각 기록과 묶어 query embedding을 만들고, memory 안 가장 가까운 embedding까지의 거리로 점수를 매김. 거리가 가장 짧은 후보의 첫 목표만 실행하고 매 cycle 다시 반복하며, policy는 촉각을 직접 읽지 않음.

**결과**

- UR5e 실로봇 peg 삽입에서 조건마다 32회 시도함. 시연에 있던 사각 peg 성공률은 verifier 없는 같은 policy의 65.6%에서 84.4%로, 원형 peg는 84.4%에서 100.0%로 오름.
- memory에 없던 모양에서 차이가 더 큼. 삼각형은 59.4%에서 87.5%, 오각형은 65.6%에서 93.8%, 별 모양은 18.8%에서 75.0%로 오름. 다섯 모양 전체의 정렬 실패는 25회에서 2회로 줄어듦.
- 보정 동작 없이 삽입만 담은 시연으로 학습한 약한 policy에서 사각 peg 성공률이 31.2%에서 75.0%로 오름. 같은 policy에 삽입 동작만 저장한 memory를 쓰면 34.4%에 그쳐, memory에 기울기·정렬 보정 동작을 넣는 것이 성능 차이를 만듦.

**한계**

VLA 하나(π0.5), 배열형 촉각 센서 하나, peg 삽입 과제 하나로만 실험했고 각 조건은 32회 시도임. verifier 없는 기준은 후보 1개만 실행하므로, 후보 8개 중 무작위나 likelihood로 고르는 비교와 다른 tactile verifier와의 비교는 없음. 방법은 보정 동작이 후보 안에 들어 있어야 고를 수 있고, 후보에 없는 동작은 만들지 못한다고 저자도 밝힘.

**누리랩 연구와의 연결**

- VLA를 다시 학습하지 않고 test-time에 후보를 골라 새 감각을 반영하는 사례임. test-time optimization과 tactile 기반 manipulation 연구에서 기준 방법으로 쓸 수 있음.
- 기울어진 peg를 바로잡는 동작 같은 보정 동작을 memory에 넣는 것이 성공률을 좌우한다는 결과는 failure recovery와 robot memory 연구로 이어짐.

*대표 그림: 측정 결과가 아니라 방법 구조를 그린 개념도로, VLA가 낸 후보 행동 a1~aN에 force/torque·촉각을 읽는 tactile memory가 점수를 매겨 하나를 고르는 흐름을 보여 줌. 아래쪽에는 memory에 담긴 회전 정렬·기울여 흔들기·미끄러뜨리기 동작과, 접근 단계에서 정렬·삽입 단계로 넘어가는 실로봇 사진이 있음.*

---

### 11. Imitation Policies Fail Between Contacts: From Target Capability to Data Requirements (74점)

[arXiv](https://arxiv.org/abs/2612.05635) · [PDF](https://arxiv.org/pdf/2612.05635) · [alphaXiv](https://www.alphaxiv.org/abs/2612.05635)

- **저자**: Jiaqian Zhu, Yang Zhang
- **분야**: Manipulation · robotics relevance 9/10 · 1차 스크리닝 74점
- **학회**: ICRA·IROS·RA-L 계열 양식 (추정) · 근거: IEEE 2단 양식, 6쪽
- **읽은 원문**: PDF 전문

> imitation learning policy의 실패 rollout 대부분이 접촉 순간이 아니라 접촉과 접촉 사이의 빈 공간 이동 구간에서 끝남을 보임. 접촉 직전 상태를 demonstration이 얼마나 촘촘히 덮는지로 학습 전에 필요한 데이터 양을 정하면, 데이터를 2배씩 늘리는 방식과 같은 목표를 학습 횟수 53~54% 적게 달성함.

**무슨 문제인가**

imitation learning으로 새 조작 기술을 가르칠 때 demonstration이 몇 개 필요한지는 수집, 학습, 평가를 되풀이하며 시행착오로 찾음. 흔히 grasp, 삽입, 놓기 같은 접촉 단계가 가장 어렵다고 보아 데이터와 센서를 접촉에 모음. 기존 data curation과 data scaling law 방법은 학습된 policy가 있어야 쓸 수 있음. DemInf는 학습 없이 최근접 이웃으로 mutual information을 추정해 demonstration에 점수를 매김. 이런 점수는 demonstration의 품질 순위만 매기고, 목표 성공률에 데이터가 몇 개 필요한지나 과제의 어느 부분에 데이터가 모자란지는 답하지 못함.

**어떻게 푸나**

DEMAND(DEMonstration Assessment from learNer Density)는 demonstration만 보고 학습 전에 성공률을 예측하는 절차임. 먼저 gripper, 물체, 장면 사이 접촉 관계가 바뀌는 순간(contact event)으로 과제를 나누고, 한 접촉이 끝난 뒤 다음 접촉이 시작될 때까지를 free-space segment로 둠. 다음으로 따로 떼어 둔 참조 demonstration의 각 접촉 시작 frame에서 학습 데이터의 10번째 최근접 frame까지 거리를 재고, 그 음의 로그를 familiarity로 씀. familiarity는 학습 데이터가 그 지점을 얼마나 촘촘히 덮는지를 나타내는 값이며, 저차원 task state 위에서 계산됨. 각 구간을 통과할 확률을 familiarity의 logistic 함수로 두고 모든 구간 확률을 곱해 demonstration n개에서의 예상 성공률을 냄(familiarity law). 출력은 목표 성공률을 넘는 가장 작은 데이터 수 n*임. 학습은 n*에서 시작해 목표에 못 미치면 데이터를 2배씩 늘리고 접촉 직전 frame에 가중치를 더 줌.

**결과**

- robomimic·MimicGen(시뮬레이션 로봇팔 조작 과제와 demonstration 모음)과 LIBERO-10(시뮬레이션 장기 조작 과제 10개)에서 policy 784개를 학습함. imitation learner 3종과 VLA 5종 모두 가장 큰 데이터 조건에서 실패 rollout의 74~95%가 접촉 사이 구간에서 끝남. BC-RNN은 이 비율이 demonstration 25개일 때 75%, 800개일 때 95%로 데이터가 늘수록 오름. 실패 rollout은 끝난 위치에 따라 접촉 안, 접촉 전 물체 놓침, 빈 공간 시간 초과로 나눔.
- demonstration 200개로 BC-RNN을 다시 학습함. 접촉 직전 20 frame(약 1초)을 지우면 성공률이 28.7%, 같은 수의 접촉 frame을 지우면 36.2%이고, 5개 과제 묶음 모두 직전 frame 쪽이 낮음. 접촉 직전 frame에 가중치를 주면 41.1%, 접촉 frame에 주면 34.3%임.
- 학습 전 예측과 실제 성공률의 Spearman 순위 상관은 familiarity law의 계수를 맞출 때 빼 둔 과제 묶음에서 0.84, 그 밖의 새 과제 묶음에서 0.79임. 데이터 수만 쓰면 0.35와 0.28, 접촉 개수와 데이터 수를 함께 쓰면 0.78과 0.53임.
- 이미 학습해 둔 결과에 목표 성공률 30%, 50%, 70%로 된 목표 45개를 다시 적용함. n*에서 시작하면 25개부터 2배씩 늘리는 방식과 같은 목표에 도달하면서 각 learner의 원래 학습 설정(published recipe)에서는 학습 횟수가 224회에서 103회로 줄어듦. 학습 step을 줄인 설정에서는 221회에서 103회로 줄어듦. 바늘을 집어 꿰는 Threading D1 과제를 처음부터 끝까지 돌린 경우 1회, 3.3 GPU-hour가 들었고 2배씩 늘리는 방식은 5~6회, 20~24 GPU-hour가 듦.

**한계**

모든 실험이 시뮬레이션이고 실로봇 결과는 없음. 접촉은 시뮬레이터에서 1 mm 이내 접촉으로 검출하고 familiarity는 저차원 task state로 계산하므로, 실제 로봇에서는 둘 다 따로 구해야 함. 예측은 이미 가진 데이터 pool의 부분집합 안에서만 되고 참조 demonstration 200개가 더 필요하며, 실패가 나타난 구간과 실패 원인이 생긴 구간은 구분하지 못했다고 저자가 밝힘.

**누리랩 연구와의 연결**

- 실패 rollout을 접촉 안, 접촉 전 물체 놓침, 빈 공간 시간 초과로 나누는 규칙은 VLA failure detection과 diagnosis 연구에서 실패 위치를 세는 기준으로 바로 쓸 수 있음.
- 학습 없이 최근접 거리만으로 데이터 부족 지점을 찾는 방식은 VLA fine-tuning 데이터 수집 계획이나 runtime OOD 감지와 묶어 실험해 볼 수 있음.

*대표 그림: 같은 demonstration 200개로 학습한 BC-RNN policy 두 개를 같은 초기 상태에서 돌린 장면 비교임. 왼쪽 균일 가중치 policy는 다섯 과제 모두 접촉 전 빈 공간에서 멈춰 실패하고(19.2~29.9초), 오른쪽 접촉 직전 frame 가중 policy는 5.2~14.9초에 성공하며, 가운데에는 주요 수치 네 개가 요약되어 있음.*

---

### 12. What Should an Embodied Policy Model Remember? Learning Policy-Sufficient Memory for Non-Markovian Robotic Control (74점)

[arXiv](https://arxiv.org/abs/2612.05151) · [PDF](https://arxiv.org/pdf/2612.05151) · [alphaXiv](https://www.alphaxiv.org/abs/2612.05151) · [코드](https://github.com/VDIGPKU/PSM)

- **저자**: Junyang Shu, Yongtao Wang
- **분야**: Manipulation · robotics relevance 9/10 · 1차 스크리닝 72점
- **학회**: AAAI 채택 · 근거: comments에 "9 pages, 4 figures. Accepted at AAAI-27 (Main Technical Track)"
- **읽은 원문**: PDF 전문

> 로봇 policy가 지금 화면에 없는 과거 사건을 기억하도록, 크기가 고정된 memory slot을 action 예측 loss만으로 함께 학습하는 모듈 PSM을 제안함. RMBench에서 Diffusion Policy의 9개 과제 평균 성공률을 5.8%에서 26.6%로 올림.

**무슨 문제인가**

블록을 원래 자리에 되돌려 놓는 과제처럼, 조작 과제 중에는 현재 관측만으로 올바른 행동이 정해지지 않는 경우가 많음. 이런 과제는 과거 관측에 의존하는 non-Markovian 제어 문제임. 기존 policy는 짧은 history, 고정 길이 action chunk, 저장해 둔 episode 검색으로 이를 근사함. 하지만 history 창 길이는 사람이 정해야 하고, 검색 방식은 추론 때 외부 episode 저장소가 필요함. LSTM·GRU 같은 recurrent memory도 크기가 고정된 상태를 갖지만, 저자는 이들이 로봇 action 예측에 무엇을 남길지를 직접 정해 주지는 않는다고 봄.

**어떻게 푸나**

PSM(Policy-Sufficient Memory)은 기존 base policy에 붙이는 memory 모듈로, 32개 slot으로 된 고정 크기 memory 행렬을 매 step 갱신함. 먼저 base policy의 multimodal encoder가 현재 관측과 language 지시를 feature token으로 바꿈. 학습되는 event query 16개가 cross-attention으로 이 token에서 event token을 뽑아, 기억할 만한 변화만 남기는 병목 역할을 함. 이어서 이전 memory slot이 query가 되어 event token을 읽고, slot마다 관련 event 요약을 얻음. 각 slot은 keep(그대로 둠), write(새 요약으로 교체), accumulate(더함), forget(학습된 빈 memory 값으로 초기화) 네 후보를 만듦. slot마다 gate가 softmax 가중치를 내고, 네 후보의 가중 합이 새 slot 값이 됨. action decoder는 base policy 표현과 갱신된 memory를 함께 입력받아 action을 출력함. memory 전용 label이나 보조 loss 없이 base policy의 원래 action loss만으로 전체를 학습하며, 학습 때도 episode를 처음부터 순서대로 통과시킴.

**결과**

- RMBench(과거 사건을 기억해야 풀리는 양팔 조작 시뮬레이션 과제 9개)에서 과제당 100회 평가함. Diffusion Policy에 PSM을 붙이면 9개 과제 평균 성공률이 5.8%에서 26.6%로 오르고, 9개 과제 모두에서 오름.
- 비교한 baseline 중 가장 강한 Mem-0(RMBench 저자들의 memory 기반 policy)에 붙이면 평균이 39.2%에서 48.2%로 오름. 9개 중 6개 과제에서 가장 높음. 과거 episode를 검색하거나 저장해 쓰는 memory 방식인 MemER와 MemoryVLA는 각각 8.7%와 19.4%임.
- Mem-0+PSM으로 과제 3개 ablation을 함. gate를 없애고 accumulate만 남기면 평균이 74.3%에서 64.7%로 내려가 Mem-0의 61.7%에 가까워짐. 학습되는 빈 memory를 고정 초기값으로 바꾸면 69.0%, event query를 빼면 70.0%임.
- 실제 양팔 로봇 AgileX PiPER에서 과제 3개를 과제당 40회 평가함. 평균 성공률이 Mem-0 단독 19.2%에서 Mem-0+PSM 27.5%로 오르고, π0.5는 7.5%임.

**한계**

LSTM이나 GRU처럼 고정 크기 상태를 갖는 단순 recurrent memory와는 비교하지 않아, 네 연산 gate 구조가 그보다 나은지는 보이지 않음. ablation은 과제 3개뿐이고, 반복 학습에 따른 편차는 보고하지 않음. 실로봇은 과제 3개, 과제당 demonstration 50개이며 Mem-0+PSM은 외부 planning module이 subtask 순서를 맞게 줘야 함. 코드는 github에 공개함.

**누리랩 연구와의 연결**

- robot memory 연구에서 무엇을 기억할지를 사람이 정하지 않고 action loss로 학습하는 고정 크기 memory의 비교 대상으로 쓸 수 있음. VLA에 붙여도 base policy 입출력을 바꾸지 않는 구조임.
- gate 가중치가 시간에 따라 기록되므로, 실패 rollout에서 memory 갱신이 잘못됐는지 실행이 틀렸는지 가르는 failure diagnosis 신호로 써 볼 수 있음.

*대표 그림: 개요 그림으로, 왼쪽은 현재 관측만으로는 블록의 원래 위치를 알 수 없는 문제 예시와 keep, write, accumulate, forget 네 연산 개념도임. 오른쪽 위는 고정 크기 memory가 action decoder에 들어가는 방법 구조이고, 오른쪽 아래는 시뮬레이션 평균 성공률 순위, 과제별 향상, 실로봇 성공률 막대그래프임.*

---

### 13. RoboIntervene: A Dataset for Learning When to Step In and How to Recover Robot Policy Execution (70점)

[arXiv](https://arxiv.org/abs/2612.05133) · [PDF](https://arxiv.org/pdf/2612.05133) · [alphaXiv](https://www.alphaxiv.org/abs/2612.05133)

- **저자**: Cixiao Zhang, Jingwei Xu, Mufan Liu, Runhao Li, Yanhao Liu, Xiangyu Xu, Yehan Zhao, Zhenbo Yu 외 1명
- **분야**: VLA · robotics relevance 9/10 · 1차 스크리닝 72점
- **읽은 원문**: PDF 전문

> VLA와 world-action model이 실제로 낸 실수에 개입 시점을 달고, 그 시점에서 실행해 성공한 tool-call 복구 궤적 12,230개를 짝지은 데이터셋을 만듦. 이 데이터로 학습한 감시·복구 모델을 붙이면 π0.5의 LIBERO-PRO 성공률이 58.75%에서 69.88%로 오름.

**무슨 문제인가**

VLA나 world-action model(WAM) 같은 robot policy는 엉뚱한 물체를 집거나 빈 gripper로 다음 동작에 넘어가도 스스로 알아채지 못함. 외부 감시자가 개입하려면 언제 끼어들지와 그 상태에서 어떻게 복구할지를 둘 다 배워야 함. 기존 실패 데이터셋은 실패 이유 설명이나 실패 시점 표시에 그치는 경우가 많음. 개입 시점과, 그 상태에서 실제로 실행해 성공한 복구 궤적을 여러 policy에 걸쳐 짝지은 데이터는 부족했음.

**어떻게 푸나**

RoboIntervene은 개입 시점 주석과 복구 궤적을 짝지은 데이터셋임. 먼저 시뮬레이션 플랫폼 3곳에서 VLA 3종(π0.5, X-VLA, DM0.5)과 WAM인 Fast-WAM을 돌려 policy rollout 29,000개를 모으고 simulator 상태를 저장함. 오류를 8개 범주(잘못된 물체 선택, 잡기 실패, 정렬·배치 오류, 진행 없음 등)로 나누고, frontier 언어 모델이 과제별 개입 규칙을 제안함. 주석 모델이 영상과 simulator 상태에 규칙을 적용해 개입 시점을 표시하고, 사람이 검토해 규칙을 고침. 그다음 개입 시점의 simulator 상태를 복원하고 GPT-6.1 Sol이 과제 카드(복구 목표, 제어 반환 조건, 합격 조건)를 보고 로봇 tool-call 코드를 생성·실행함. 합격 조건을 만족하고 품질 검토를 통과한 궤적만 남김. 이 데이터로 Qwen3.8-27B를 따로 fine-tuning해 개입 여부를 판단하는 Monitor와 tool-call 복구 코드를 만드는 Corrector를 얻음(둘을 합쳐 RoboIntervene-Base). 실행 중에는 Monitor가 개입을 요청하고, Corrector가 복구한 뒤 원래 policy에 제어를 돌려줌.

**결과**

- 개입 판단 F1을 held-out 데이터에서 잼. LIBERO-PRO(물체·위치를 바꿔 VLA의 암기 여부를 보는 시뮬레이션 조작 benchmark)에서 fine-tuning 전 Qwen3.8-27B의 21.84%가 Monitor의 92.43%로 오름. RoboTwin 2.0(양팔 조작 시뮬레이션 benchmark)은 31.90%에서 91.45%, RoboDojo(조작 policy 종합 평가 benchmark)는 16.33%에서 81.90%로 오름.
- π0.5를 고정하고 감시·복구만 붙인 closed-loop 성공률은 LIBERO-PRO 58.75%에서 69.88%, RoboTwin 2.0 48.45%에서 54.95%, RoboDojo 10.21%에서 12.41%로 오름. 비교 대상은 policy 단독뿐이고 다른 실패 감지·복구 방법과는 비교하지 않음.
- 원래 성공하던 episode의 97.66~99.07%는 개입 후에도 성공을 유지함. 원래 실패한 episode 중 성공으로 바뀐 비율은 LIBERO-PRO 30.30%, RoboTwin 2.0 13.97%, RoboDojo 2.55%임.
- 데이터 수집에 쓰지 않은 MolmoAct2에 그대로 붙이면 LIBERO-PRO 160개 설정에서 성공률이 58.00%에서 63.20%로 오름. LIBERO-Plus(카메라 시점, 배경 texture 등 교란을 더해 VLA의 robustness를 보는 benchmark)에서는 83.64%에서 86.14%로 오름.

**한계**

모든 데이터와 평가가 시뮬레이션이고 실로봇 실험은 없음. 복구 궤적은 simulator 상태 복원과 frontier 모델의 코드 생성에 기대므로, 실제 환경에서 같은 방식으로 데이터를 모을 수 있는지는 보이지 않음. RoboDojo에서는 성공률 상승이 2.2퍼센트포인트에 그치고, 데이터셋은 공개 예정이라고만 밝힘.

**누리랩 연구와의 연결**

- VLA 실행 중 failure detection과 recovery를 언제 개입할지와 어떻게 복구할지로 나누어 각각 supervision을 준 데이터임. 우리 failure detection·recovery 연구의 학습 데이터나 비교 대상으로 쓸 수 있음.
- 개입 시점의 simulator 상태를 복원해 복구를 다시 실행하는 수집 절차는 counterfactual하게 여러 복구 방법을 비교하는 실험 설계에 그대로 가져다 쓸 수 있음.

*대표 그림: 왼쪽은 서로 다른 policy와 플랫폼에서 같은 종류의 오류(잘못된 물체를 집음, 빈 gripper로 다음 동작에 넘어감)가 나는 장면을 목표 물체와 실제로 다룬 물체에 상자를 쳐서 보여 줌. 오른쪽은 상자 안 물체의 방향을 바로잡는 복구 예시와 플랫폼별 복구 기록 수(LIBERO-PRO 4,230개, RoboTwin 2.0과 RoboDojo 각 4,000개)를 보여 주는 데이터셋 개요 그림임.*

---

### 14. JPT-Pruner: Joint Patch-Token Pruning for Vision-Language-Action Models (70점)

[arXiv](https://arxiv.org/abs/2612.05108) · [PDF](https://arxiv.org/pdf/2612.05108) · [alphaXiv](https://www.alphaxiv.org/abs/2612.05108)

- **저자**: Zhengxin Li, Chongzhen Tian, Hui Yuan, Longyue Qian, Tao Zhou, Jinglin Zhang
- **분야**: VLA · robotics relevance 8/10 · 1차 스크리닝 74점
- **읽은 원문**: PDF 전문

> VLA가 직전 관측에서 만든 LLM attention을 현재 화면으로 옮겨, vision encoder 앞의 patch와 LLM 앞의 token을 학습 없이 함께 줄임. LIBERO에서 patch와 token을 함께 줄이면 π0.5의 성공률이 96.47%에서 96.07%로 거의 유지되고, episode당 VE 계산은 약 절반으로 줄어듦.

**무슨 문제인가**

VLA는 장면마다 수백 개의 visual token을 처리하지만 배경이나 과제와 무관한 물체가 많아 계산이 낭비됨. vision encoder(VE) 앞에서 patch를 버리면 VE와 LLM 계산이 모두 줄지만, 인코딩 전에 정보를 잃어 성공률이 낮아짐. VE 뒤에서 token을 버리면 성능은 잘 유지되지만 VE 계산은 그대로임. 무엇을 남길지 정하는 신호도 문제임. 이미지 saliency나 VE attention은 언어 지시와 무관하고, 현재 LLM attention은 pruning 시점에 아직 계산되지 않음.

**어떻게 푸나**

JPT-Pruner(Joint Patch-Token Pruner)는 VE 앞의 patch pruning과 VE 뒤의 token pruning을 각자 다른 예산으로 수행하며, 모델 구조와 가중치는 바꾸지 않음. 첫 관측에서는 이미지 edge 세기로 patch를 고르고 VE attention으로 token을 고름. 이후 관측에서는 직전 추론의 LLM attention을 층마다 head 평균한 뒤, 마지막 8개 층의 attention 행렬을 곱해 층 사이 전달을 누적함(attention rollout). 그리고 언어 token이 각 visual token에 준 attention을 중요도로 씀. 직전에 버려져 점수가 없는 칸은 주변 3×3 칸 점수의 가중 평균으로 채움. 현재 patch마다 직전 이미지의 주변 창에서 SSIM이 가장 높은 patch를 찾아 그 점수를 물려받음. token은 VE feature의 cosine similarity로 같은 방식의 matching을 함. wrist camera 화면은 움직임이 커서 현재 edge 점수를 곱해 보정하고, 선택은 Gumbel noise를 더한 Top-K sampling으로 함. 출력은 남길 patch와 token의 목록이며, LLM 추론이 끝날 때마다 attention cache를 갱신함.

**결과**

- LIBERO(Spatial, Object, Goal, Long 네 묶음의 시뮬레이션 조작 과제)에서 π0.5에 view당 token 64개만 남기는 token-only 설정의 평균 성공률은 96.45%임. pruning 없는 모델은 96.47%이고, episode당 전체 FLOPs는 51.73% 줄어듦. 같은 예산에서 DivPrune은 95.50%, VLA-Pruner는 95.74%임.
- patch 128개와 token 96개를 남기는 joint 설정은 episode당 VE 계산을 22,276에서 11,142 GFLOPs로 거의 절반으로 줄이고 성공률 96.07%를 보임. 추론 1회 latency는 57.83ms에서 41.94ms로 줄어 1.38배 빨라짐. patch만 64개로 줄이면 성공률이 81.84%로 내려가고 episode당 관측 수가 늘어 전체 FLOPs 절감도 줄어듦.
- OpenVLA-OFT에서 같은 joint 설정의 성공률은 95.95%로, pruning 없는 97.05%보다 1.1퍼센트포인트 낮고 전체 FLOPs는 52.45% 줄어듦.
- 실제 xArm 850에서 노란 블록을 접시에 놓는 과제를 세 장면(정지, 복잡한 배치, 잡기 전 목표 이동)에서 장면당 50회 평가함. 성공률은 pruning 전후 100%와 100%, 96%와 98%, 98%와 96%이고 전체 FLOPs는 58.2~61.7% 줄어듦. 목표를 세 번 옮기는 조건에서 matching을 끄면 10회 중 1회, 켜면 10회 중 10회 성공함.

**한계**

LIBERO는 물체가 잡히기 전까지 움직이지 않아, 시뮬레이션에서 matching을 끈 경우와의 성공률 차이는 0.30퍼센트포인트에 그침. matching의 효과는 탐색 창을 9×9로 넓힌 실로봇 10회 실험으로만 크게 드러나며, 실로봇 과제는 블록 놓기 한 종류임. attention rollout에 쓰는 층 수와 sampling temperature 같은 hyperparameter를 평가에 쓴 LIBERO 네 묶음에서 그대로 골랐고, 코드는 공개 예정이라고만 적혀 있음.

**누리랩 연구와의 연결**

- 직전 관측의 LLM attention을 현재 화면으로 옮기는 방식은 VLA가 어디를 보는지를 시간에 따라 추적하는 도구로도 쓸 수 있음. 목표가 옮겨졌을 때 attention을 놓쳐 실패하는 사례는 failure detection 연구에서 관찰 대상이 됨.
- wrist camera 위주의 manipulation에서 VE 계산을 절반으로 줄이는 학습 없는 방법이라, test-time optimization처럼 추론을 여러 번 돌리는 VLA 실험의 계산 부담을 줄이는 데 바로 붙여 볼 수 있음.

*대표 그림: π0.5에 view당 token 96개를 남긴 조건에서 성공률을 episode당 전체 FLOPs(왼쪽)와 VE FLOPs(오른쪽)에 대해 찍은 측정 결과 그림임. 이 방법의 token-only 점은 pruning 없는 모델의 점선보다 위에 있고, joint와 patch-only 점은 VE FLOPs가 약 11과 8 TFLOPs로 다른 방법(약 14~22)보다 왼쪽에 놓임.*

---

### 15. What Transfers to Action: Linking VLM Capabilities to VLA Performance (68점)

[arXiv](https://arxiv.org/abs/2612.05699) · [PDF](https://arxiv.org/pdf/2612.05699) · [alphaXiv](https://www.alphaxiv.org/abs/2612.05699)

- **저자**: Pengyu Yan, Yichen Zhu, Kaixuan Wang, Zecong Tang, Shaojia Xing, Yechi Liu, Haoran Li, Lingyi Meng 외 5명
- **분야**: VLA · robotics relevance 9/10 · 1차 스크리닝 72점
- **읽은 원문**: PDF 전문

> VLM backbone 5개로 각각 VLA를 학습해, 조작 관련 VQA 정답률이 높은 backbone일수록 시뮬레이션 조작 성공률도 높은지 확인함. multi-view 입력에서 두 값의 Pearson 상관계수는 0.845였고, backbone 내부 특징을 바꿔 넣으면 VLA 행동도 그쪽으로 움직였음.

**무슨 문제인가**

VLA는 VLM을 backbone으로 써서 사전학습 지식을 로봇 제어에 가져오려 함. 그런데 VLA로 fine-tuning하는 동안 VLM 능력이 유지되는지, 약해지는지, 바뀌는지는 따로 확인된 적이 적음. 기존 embodied VQA benchmark는 VLM만 평가하고 closed-loop 제어 성능과 잇지 않았음. backbone을 바꿔 VLA 성능을 비교한 연구는 있었지만, 어떤 세부 능력이 성능을 예측하는지와 내부 표현이 행동에 쓰이는지는 다루지 않았음.

**어떻게 푸나**

저자는 VLM-VLA라는 분석 틀을 만들고, 이를 benchmark와 분석 절차 두 부분으로 나눔. VLM-VLA-Bench는 AgiBotWorld, DROID, RoboTwin 2.0, ViFailback 로봇 데이터에서 만든 객관식 문제 11,376개임. 문제는 공간 이해, 지시 대상 찾기, 계획, 진행도와 실패 판단의 4개 범주, 10개 과제로 나뉨. 입력은 단일 시점, 다중 시점, 시간 순서, 다중 시점 시간 순서의 4가지로 나눠 따로 채점함. 상관 분석에서는 VLM 5개를 같은 π0 계열 구조(StarVLA의 PI-v3)에 넣어 VLA를 학습하고, VQA 정답률과 RoboTwin 50개 과제 평균 성공률의 상관을 잼. 개입 분석에서는 두 물체 위치를 바꾸거나(Q1) 지시문에서 옮길 물체와 기준 물체를 바꾼(Q2) 사실·반사실 장면 쌍을 씀. 이 VLA에서는 VLM backbone의 층(0, 2, ..., 30층)마다 projector가 있어 그 층의 feature를 action expert로 넘김. 이 projector 중 하나의 출력만 반대 조건의 값으로 바꿔 넣고(activation patching), 예측 행동이 반대 조건 행동 쪽으로 얼마나 움직이는지 비율 q로 잼. 또 VQA 답에 민감한 VLM channel 위치로부터 행동에 민감한 VLA channel 위치를 맞히는 선형 ridge 회귀를 학습함.

**결과**

- 상관 분석: multi-view 입력 VLA의 RoboTwin(시뮬레이션 양팔 조작 과제 50개 모음) 성공률은 multi-view VQA 정답률과 Pearson r 0.845로 상관됨. 단일 시점 VQA 정답률과는 0.693임. 다만 backbone이 5개뿐이라 Spearman 순위 상관의 p값은 0.133임.
- 시간 순서 입력: 과거 프레임을 넣으면 5개 backbone 모두 성공률이 오름(Qwen3.5-9B 기준 81.94%에서 88.98%). 하지만 같은 multi-view 시간 순서 입력으로 잰 VQA 정답률과의 Pearson r은 0.694로, multi-view의 0.845보다 낮았음.
- activation patching: 한 projector 출력만 반대 조건 값으로 바꾸면 18층까지는 평균 q가 0.031 미만임. 28층에서 Q1 0.2369, Q2 0.2383으로 가장 크고, 16쌍 모두 양방향으로 반대 조건 행동 쪽으로 움직였음.
- channel 위치 예측: 학습하지 않은 장면 8쌍에서 예측한 VLA channel과 실제 channel의 겹침이 Q1 21.16%, Q2 15.05%임. 같은 층에서 무작위로 고른 VLM channel을 쓰면 18.04%, 14.92%라서 차이가 작음.

**한계**

VLA 비교는 backbone 5개, RoboTwin 시뮬레이션 한 곳뿐이고 실로봇 실험은 없음. 순위 상관의 p값이 0.083~0.133이라 통계적으로 유의하다고 보기 어렵고, multi-view 설정에서는 Qwen3.5-2B(81.14%)가 4B(79.40%)보다 높았음. 개입 분석은 한 VLA에서 위치·역할 바꾸기 두 종류만 다뤘고, channel 예측은 무작위 기준보다 1~3퍼센트포인트 높은 수준임.

**누리랩 연구와의 연결**

- VLA backbone을 고를 때 학습 전에 VQA 정답률로 성능을 미리 가늠하는 근거가 됨. benchmark의 진행도와 실패 판단 범주에는 관찰된 실패의 low-level 원인을 고르는 과제(LER)가 있어 failure detection용 VLM을 고르는 데 그대로 쓸 수 있음.
- 사실·반사실 장면 쌍으로 projector 출력을 바꿔 넣는 절차는 counterfactual reasoning 연구에서 VLA가 어느 층의 정보로 행동을 정하는지 확인하는 도구로 쓸 수 있음.

*대표 그림: 측정 결과가 아니라 연구 절차를 그린 개요도임. 네 로봇 데이터셋으로 만든 benchmark로 VLM 12개를 평가해 5개를 고르고(왼쪽), 이를 backbone으로 VLA를 RoboTwin에서 학습·평가한 뒤(오른쪽), 두 결과를 상관 분석과 개입 분석으로 잇는 흐름(아래)을 보여 줌.*

---

## 오늘의 흐름

- **고정된 VLA를 test-time에 고르고 조정하기**: policy 가중치는 그대로 두고, 여러 후보 행동 중 하나를 고르거나 생성 과정을 바깥 신호로 조정하는 방법이 여럿 나옴. 고르거나 조정하는 기준은 작업 단계 판정, 촉각 기억, 지시문에서 만든 3D value map으로 서로 다름. [Pass-Critic](https://arxiv.org/abs/2612.05317), [Act with Sight, Verify by Touch](https://arxiv.org/abs/2612.05625), [LangSteer](https://arxiv.org/abs/2612.04646)
- **실패 지점을 찾아 학습 신호로 바꾸기**: 실패 rollout에서 처음 잘못된 구간을 찾아 그 구간만 고치거나, 개입 시점과 복구 궤적을 짝지어 데이터로 만듦. 실패가 주로 접촉과 접촉 사이의 빈 공간 이동 구간에서 일어난다는 분석도 실패 위치를 찾는 같은 흐름에 속함. [Agentic Hill Climbing](https://arxiv.org/abs/2612.05579), [RoboIntervene](https://arxiv.org/abs/2612.05133), [InSync](https://arxiv.org/abs/2612.04415), [Imitation Policies Fail Between Contacts](https://arxiv.org/abs/2612.05635)
- **world model을 관측 재현이 아니라 행동 기준으로 맞추기**: world model을 실제 영상과 비슷하게 만드는 대신, 성공한 행동으로 이어진 상상이나 카메라와 무관한 행동 결과를 기준으로 학습함. 주행 쪽에서는 모델이 스스로 벗어난 상태의 복구 시연과 사건 유무만 다른 장면 쌍으로 world-action model을 학습함. [Self-Imagination Post-Training](https://arxiv.org/abs/2612.06153), [View-Independent Consequences](https://arxiv.org/abs/2612.05956), [CLoSe-WAM](https://arxiv.org/abs/2612.05381)
- **VLA memory는 넣기만 해서는 쓰이지 않음**: 과거 장면을 넣어 주는 것만으로는 policy가 그 장면을 쓰지 않음. 무엇을 기억할지를 action loss나 과거 사건 복원 loss로 학습시킨 두 논문이 같은 날 나옴. [S²Mem](https://arxiv.org/abs/2612.06133), [Policy-Sufficient Memory](https://arxiv.org/abs/2612.05151)
- **촉각을 VLA에 붙이는 가벼운 방법**: 촉각 encoder를 새로 학습하지 않고 촉각을 영상 속 색으로 보여 주거나, 후보 행동을 고르는 검증 단계에서만 촉각을 씀. [SeeingTouch](https://arxiv.org/abs/2612.06044), [Act with Sight, Verify by Touch](https://arxiv.org/abs/2612.05625)

## 해볼 만한 연구

### 상상 단계에서 실패를 미리 잡을 수 있는가
- 질문: World Action Model(world model이 상상한 미래 장면에서 action expert가 행동을 뽑는 구조)이 상상한 미래만 보고 실행 전에 실패 rollout을 가려낼 수 있는지 밝힘.
- 첫 실험: 성공 rollout과 실패 rollout에서 상상한 미래 latent를 모아 간단한 분류기를 학습함. 실제 실행 뒤 관측으로 학습한 실패 분류기와 감지 시점·정확도를 비교함.
- 가장 가까운 연구: [Self-Imagination Post-Training](https://arxiv.org/abs/2612.06153)은 성공한 상상을 학습 target으로만 쓰고, 실패한 상상을 감지 신호로 쓰지는 않음.

### 과거 장면을 바꿔서 memory 의존을 진단하기
- 질문: memory를 쓰는 VLA가 실패했을 때, 원인이 잘못 기억한 것인지 기억을 읽고도 잘못 실행한 것인지 가를 수 있는지 밝힘.
- 첫 실험: memory에 들어간 과거 프레임 하나만 바꿔 넣고 행동이 바뀌는지 봄. S²Mem과 Policy-Sufficient Memory 두 구조에서 실패 rollout별로 이 개입 결과와 실제 실패 원인을 대조함.
- 가장 가까운 연구: [S²Mem](https://arxiv.org/abs/2612.06133)은 같은 개입을 성능 검증에만 썼고, [Policy-Sufficient Memory](https://arxiv.org/abs/2612.05151)는 memory를 얼마나 갱신할지 정하는 gate 가중치만 기록함. 둘 다 실패 진단에는 쓰지 않음.

### 실패 위치 분석과 test-time 후보 선택을 잇기
- 질문: 실패가 몰리는 구간(접촉 사이 이동)에서만 후보 행동을 여럿 뽑아 고르면, 전 구간에서 고르는 것과 비슷한 성공률을 더 적은 계산으로 얻는지 밝힘.
- 첫 실험: π0.5에 Pass-Critic식 후보 선택을 붙이고, 모든 chunk에서 고르는 경우와 접촉 사이 구간에서만 고르는 경우의 성공률과 추론 횟수를 비교함.
- 가장 가까운 연구: [Imitation Policies Fail Between Contacts](https://arxiv.org/abs/2612.05635)는 실패 위치를 데이터 수집 계획에만 쓰고, [Pass-Critic](https://arxiv.org/abs/2612.05317)은 구간을 가리지 않고 매 chunk마다 판정함.

## 꼭 읽을 논문

- [S²Mem](https://arxiv.org/abs/2612.06133): 저장 단계, 표현 보존 loss, 복원 loss를 하나씩 빼 보는 통제 실험과 양팔 실로봇 결과가 있어 VLA memory 설계의 기준점이 됨.
- [View-Independent Consequences](https://arxiv.org/abs/2612.05956): world model을 planning이 아니라 학습 때 critic의 감독 신호로만 쓰는 방식이라 world model 쓰임새를 넓혀 줌.
- [Agentic Hill Climbing](https://arxiv.org/abs/2612.05579): 실패 rollout의 첫 오류 구간만 고쳐 성공 데이터를 만들고 policy에 되먹이는 전체 흐름을 보여 줌.
- [Pass-Critic](https://arxiv.org/abs/2612.05317): 후보 행동의 실패를 너무 일찍 한 행동, 이미 끝난 행동, 막힌 행동으로 나눠 대응을 달리하는 구조가 failure recovery 설계에 바로 쓰임.
- [Self-Imagination Post-Training](https://arxiv.org/abs/2612.06153): 배포 뒤 성공·실패 label 하나만으로 World Action Model을 고치는 절차와 실로봇 4개 과제 결과가 있음.

---

<details>
<summary><strong>전체 1차 스크리닝 결과 (651편, 점수순)</strong></summary>

<table><thead><tr><th>#</th><th>제목</th><th>점수</th><th>Robotics</th><th>분야</th><th>한 줄 근거</th></tr></thead><tbody>
<tr><td>1</td><td><a href='https://arxiv.org/abs/2612.06133'>S$^2$Mem: From Sparse Cues to Decision-Relevant Memory in Vision-Language-Action Models</a></td><td>85</td><td>10</td><td>VLA</td><td>초록 전문 확인: dual sparsity를 짚은 VLA memory 설계에 RoboTwin-MeM 96.3%, 양팔 실로봇 7개 설정 80.9%(+41.4pp), counterfactual 이력 개입 검증까지 있어 우선 주제와 직결되는 강한 실험임</td></tr>
<tr><td>2</td><td><a href='https://arxiv.org/abs/2612.05317'>Pass-Critic: A Phase-Semantic Critic with Online-to-Offline Memory for Deployed Vision-Language-Action Policies</a></td><td>84</td><td>9</td><td>VLA</td><td>VLA 후보 chunk를 phase critic으로 검증하고 recovery와 dual memory를 쓰는 test-time 폐루프임. 4개 manipulation benchmark에서 π0.5 성공률을 최대 15퍼센트포인트 올림.</td></tr>
<tr><td>3</td><td><a href='https://arxiv.org/abs/2612.05956'>The Camera Changes the Image, Not the Physics: Learning Robot Policies from View-Independent Consequences</a></td><td>82</td><td>10</td><td>Manipulation</td><td>action-conditioned world model이 novel view에서도 행동 consequence를 예측한다는 관찰로 view-robust policy를 학습하는 새 formulation이며 Diffusion Policy·pi0·GR00T와 실로봇에서 검증함.</td></tr>
<tr><td>4</td><td><a href='https://arxiv.org/abs/2612.04415'>InSync: Aligning System 1 and System 2 in Agentic Robotics via Reinforcement Learning</a></td><td>80</td><td>9</td><td>VLA</td><td>VLM planner와 VLA 실행을 world-state verifier 보상으로 정렬하는 RL로, 실행 결과 추적 문제를 다루고 여러 low-level policy로 전이됨.</td></tr>
<tr><td>5</td><td><a href='https://arxiv.org/abs/2612.05579'>Agentic Hill Climbing: Test-Time Policy Optimization for Robot Learning</a></td><td>78</td><td>9</td><td>Manipulation</td><td>배포 중 agent 제어 대신 test-time에 시뮬레이터를 구성해 정책 실패를 교정하는 새 패러다임임. test-time policy optimization 주제에 직접 맞고 실로봇 포함이나 초록에 수치가 없음.</td></tr>
<tr><td>6</td><td><a href='https://arxiv.org/abs/2612.05381'>CLoSe-WAM: Closed-Loop Self-Correction for World-Action Driving Models</a></td><td>78</td><td>7</td><td>World Model</td><td>driving world-action model이 teacher 복구 궤적과 counterfactual 쌍으로 학습하고 배포 시 heading 보정까지 하는 closed-loop self-correction임. NavSafe SOTA이나 driving 한정임.</td></tr>
<tr><td>7</td><td><a href='https://arxiv.org/abs/2612.05625'>Act with Sight, Verify by Touch: Adapting VLAs to Object Insertion via Tactile Memory Retrieval</a></td><td>76</td><td>9</td><td>VLA</td><td>촉각 memory를 test-time verifier로 써 VLA 후보 행동을 재순위화함. 실로봇 삽입에서 미등록 형상 18.8에서 75.0%로 오른 점이 강력하며 tactile과 test-time 주제에 맞음.</td></tr>
<tr><td>8</td><td><a href='https://arxiv.org/abs/2612.04646'>LangSteer: Inference-Time Steering of Generative Policies with Language-Derived Value Maps</a></td><td>74</td><td>9</td><td>Manipulation</td><td>VLM value map의 gradient를 denoising에 주입하는 inference-time steering으로 재학습 없이 언어 변형에 강건함. 실로봇 검증 포함.</td></tr>
<tr><td>9</td><td><a href='https://arxiv.org/abs/2612.05635'>Imitation Policies Fail Between Contacts: From Target Capability to Data Requirements</a></td><td>74</td><td>9</td><td>Manipulation</td><td>실패가 접촉 사이 구간에서 주로 발생한다는 관찰(784개 정책, 74~95%)과 demonstration 커버리지 기반 성공 예측을 제시함. failure 분석과 데이터 계획에 새 관점을 주나 시뮬레이션 위주임.</td></tr>
<tr><td>10</td><td><a href='https://arxiv.org/abs/2612.06044'>SeeingTouch: Grounding Touch in Vision for Contact-Rich Manipulation</a></td><td>74</td><td>9</td><td>Manipulation</td><td>촉각을 그리퍼 RGB 디스플레이에 렌더링해 vision policy가 보게 하는 새 표현임. 실로봇 1,400회 시험에서 파라미터를 줄이고 미지 센서에도 전이함.</td></tr>
<tr><td>11</td><td><a href='https://arxiv.org/abs/2612.06153'>Aligning Imagination to Action: Self-Imagination Post-Training for World Action Models</a></td><td>74</td><td>9</td><td>World Model</td><td>성공 rollout에서 world model이 상상한 미래를 다시 supervision으로 써 imagination을 action에 정렬하는 WAM post-training임. 문제 정의가 명확하고 실로봇 포함임.</td></tr>
<tr><td>12</td><td><a href='https://arxiv.org/abs/2612.05108'>JPT-Pruner: Joint Patch-Token Pruning for Vision-Language-Action Models</a></td><td>74</td><td>8</td><td>VLA</td><td>VLA의 patch와 token을 함께 pruning해 LIBERO π0.5에서 FLOPs 51.7% 절감에 SR 0.02퍼센트포인트 하락을 보이고 OpenVLA-OFT 및 실로봇에서도 확인함.</td></tr>
<tr><td>13</td><td><a href='https://arxiv.org/abs/2612.05133'>RoboIntervene: A Dataset for Learning When to Step In and How to Recover Robot Policy Execution</a></td><td>72</td><td>9</td><td>VLA</td><td>VLA/WAM 실패 지점과 복구 trajectory 12k개를 모은 intervention 데이터셋으로 failure detection과 recovery 주제에 직접 맞음. 시뮬레이션 기반이나 pi0.5 성공률이 13~21% 상대 향상됨.</td></tr>
<tr><td>14</td><td><a href='https://arxiv.org/abs/2612.05151'>What Should an Embodied Policy Model Remember? Learning Policy-Sufficient Memory for Non-Markovian Robotic Control</a></td><td>72</td><td>9</td><td>Manipulation</td><td>고정 크기 slot 기반으로 policy에 필요한 memory를 학습하는 방식으로 robot memory 주제에 직접 맞음. RMBench에서 Diffusion Policy 5.8에서 26.6%로 오르고 실로봇 포함임.</td></tr>
<tr><td>15</td><td><a href='https://arxiv.org/abs/2612.05699'>What Transfers to Action: Linking VLM Capabilities to VLA Performance</a></td><td>72</td><td>9</td><td>VLA</td><td>VLM 능력과 VLA 성능의 관계를 benchmark와 activation patching 반사실 개입으로 분석함. VLA 이해에 유용한 분석이나 새 방법은 아님.</td></tr>
<tr><td>16</td><td><a href='https://arxiv.org/abs/2612.06147'>LoopEngine: Recursive Self-Improvement of Generalist Robot Policies from Deployment Rollouts</a></td><td>72</td><td>9</td><td>VLA</td><td>배포 중 성공 및 실패 rollout을 binary 결과만으로 그룹 비교해 재귀적으로 post-training함. 실패 활용 formulation이 좋고 실로봇 포함이나 수치는 초록에서 확인 불가임.</td></tr>
<tr><td>17</td><td><a href='https://arxiv.org/abs/2612.05210'>SpecWAM: Unlocking Real-Time World Action Models in One GPU-Hour with Draft-and-Correct Decoding</a></td><td>72</td><td>8</td><td>World Model</td><td>world action model의 action chunk 생성을 draft-and-correct decoding으로 최대 23.7배 가속하고 RoboTwin·LIBERO에서 teacher와 동등함을 보인 test-time 효율 기법이나 실로봇은 초록에서 확인 불가.</td></tr>
<tr><td>18</td><td><a href='https://arxiv.org/abs/2612.06199'>Toccata: Scaling Dexterous Hand-Object Tracking with Physics Simulation Gradients</a></td><td>72</td><td>8</td><td>World Model</td><td>학습한 world model이 접촉을 부드럽게 해 gradient 기반 dexterous hand-object tracking을 가능하게 함. PPO 대비 연산 최대 28배 절감으로 새 학습 패러다임임.</td></tr>
<tr><td>19</td><td><a href='https://arxiv.org/abs/2612.06252'>Agentic Data Curation: Coding Agents Can Train Policies to Privileged-Code Success Rates</a></td><td>72</td><td>8</td><td>Manipulation</td><td>coding agent가 데모 생성 코드를 반복 개선해 정책 성공률을 34.5에서 98.0%로 올림. 새 agentic 데이터 큐레이션 패러다임이며 VLA까지 검증하나 privileged teacher 의존임.</td></tr>
<tr><td>20</td><td><a href='https://arxiv.org/abs/2612.05733'>Think Less, Act Better: Adaptive Reasoning for Vision-Language-Action Models</a></td><td>70</td><td>9</td><td>VLA</td><td>언제 얼마나 추론할지를 self-distillation으로 학습해 reasoning을 40.85% 줄이며 성공률을 유지함. 인과 개입 분석과 실로봇 검증이 있음.</td></tr>
<tr><td>21</td><td><a href='https://arxiv.org/abs/2612.06043'>DemoPrior: Learning a One-Shot Demo-to-Action Policy for Unseen Robot Tasks</a></td><td>70</td><td>9</td><td>VLA</td><td>단일 demonstration 영상에서 의미 및 공간 구조를 뽑아 action prior로 변환하는 one-shot demo-to-action VLA임. 다양한 영상 출처의 실로봇 검증이나 성공률 기준이 40% 수준임.</td></tr>
<tr><td>22</td><td><a href='https://arxiv.org/abs/2612.06289'>SuGA: Surgical Gradient Alignment for Multi-Task Robot Learning</a></td><td>70</td><td>9</td><td>VLA</td><td>noise level과 모듈별 gradient 충돌 분석에 근거해 multi-task VLA post-training을 개선함. 실로봇 이중팔에서 20.0에서 55.0%로 오르고 추론 비용이 없음.</td></tr>
<tr><td>23</td><td><a href='https://arxiv.org/abs/2612.05720'>ARISE: Understanding Failure Modes and Improving the Performance of RLT in Practice</a></td><td>70</td><td>9</td><td>VLA</td><td>frozen VLA의 RL Token 방식이 실패하는 원인(critic hacking 등)을 분석하고 5가지 기법으로 복구함. 정밀 조작 3개 벤치에서 샘플 효율이 2배 이상 좋아지나 시뮬레이션 중심이고 분류상 cs.CL로 잘못 올라온 것으로 보임.</td></tr>
<tr><td>24</td><td><a href='https://arxiv.org/abs/2612.04994'>In4Graph: Incremental Global-Temporal 4D Scene Graph Generation for Dynamic Human Environments</a></td><td>70</td><td>8</td><td>Embodied AI</td><td>incremental 4D scene graph 생성이라는 새 formulation과 benchmark를 제안해 temporal R@10을 17.3점 올림. VirtualHome 시뮬레이션 평가임.</td></tr>
<tr><td>25</td><td><a href='https://arxiv.org/abs/2612.05977'>Beyond Joint Generation: Learning Visual--Action Consistency in World Action Models for Cross-Embodiment Navigation</a></td><td>70</td><td>8</td><td>World Model</td><td>world action model의 visual-action 일관성 격차를 정의하고 TCAC·VISTA 목적으로 해결해 OpenFly 성공률 26.2%에서 64.3%로 올림, counterfactual 개입 분석도 있으나 실로봇은 확인 불가.</td></tr>
<tr><td>26</td><td><a href='https://arxiv.org/abs/2612.06076'>Exploration through Splicing</a></td><td>70</td><td>8</td><td>Manipulation</td><td>샘플 경로를 잘라 이어 붙이는 training-free splicing으로 VLA, world-model planner, diffusion planner에 공통 적용되는 test-time 도구임. 향상 폭이 작지만 범용적임.</td></tr>
<tr><td>27</td><td><a href='https://arxiv.org/abs/2612.05175'>AwakenWM: Scaling Video World Models by Eliciting Broad Visual Dynamics</a></td><td>70</td><td>7</td><td>World Model</td><td>광범위 시각 동역학을 생성 데이터로 끌어내 video world model을 780시간만으로 SolarWM 대비 2.8배 data 효율로 학습함. 로봇 직접 실험은 확인 불가함.</td></tr>
<tr><td>28</td><td><a href='https://arxiv.org/abs/2612.04922'>Coarse-to-Refine: Trajectory Self-Refinement in Single Autoregressive Pass for Driving VLA</a></td><td>70</td><td>6</td><td>VLA</td><td>driving VLA에 coarse-to-refine 단일 pass 추론을 도입해 NAVSIM v1 PDMS 92.1 SOTA를 냄. IL과 RL 모두 이득을 보이나 driving 시뮬레이션 평가임.</td></tr>
<tr><td>29</td><td><a href='https://arxiv.org/abs/2612.05268'>CrossWAM: Imagine, Execute, Refine for Zero-Shot Cross-Embodiment Manipulation</a></td><td>68</td><td>9</td><td>World Model</td><td>embodiment에 무관한 상상 미래와 imagination-observation refiner로 zero-shot cross-embodiment를 수행함. RoboTwin에서 최대 22.1% 향상이고 실로봇 두 플랫폼 검증함.</td></tr>
<tr><td>30</td><td><a href='https://arxiv.org/abs/2612.05971'>Next-WAM: Any-to-any World Action Model for Robotic Manipulation</a></td><td>68</td><td>9</td><td>VLA</td><td>이해, 생성, 행동 expert를 통합한 any-to-any WAM으로 추론 시 미래 이미지 생성 없이 예측을 supervision으로 활용함. LIBERO 98.4%, LIBERO-Plus 72.5%이나 구조적 변형 중심임.</td></tr>
<tr><td>31</td><td><a href='https://arxiv.org/abs/2612.06308'>Introspective Features for Failure Prediction in Vision-Language-Action Models</a></td><td>68</td><td>9</td><td>VLA</td><td>attention, value, hidden state 등 내부 신호의 관계로 VLA failure를 조기에 예측함. failure prediction 주제에 맞고 3개 정책군에서 검증하나 LIBERO 시뮬레이션뿐임.</td></tr>
<tr><td>32</td><td><a href='https://arxiv.org/abs/2612.05580'>Selecting Meaningful Images: The Importance of Global and Local Visual Cues in EQA</a></td><td>68</td><td>8</td><td>Embodied AI</td><td>EQA에서 전역과 지역 시각 단서로 frame을 선택해 OpenEQA LLM-Match 70.8%로 SOTA를 15.5퍼센트포인트 경신함. 로봇 실험 없이 benchmark 평가임.</td></tr>
<tr><td>33</td><td><a href='https://arxiv.org/abs/2612.05789'>Learning Task Completion: Unified Training for VLA and Egocentric Video</a></td><td>68</td><td>8</td><td>VLA</td><td>VLA의 과제 완료 인식(over-acting, premature stop)과 memory·event supervision을 통합 학습하는 방식이며 실패 모드 진단 면에서 우선 주제에 맞으나 실로봇 근거는 초록에서 확인 불가.</td></tr>
<tr><td>34</td><td><a href='https://arxiv.org/abs/2612.04466'>CASC: Cross-Attention Safety Critic for Failure Prediction and Mitigation</a></td><td>68</td><td>8</td><td>VLA</td><td>VLA의 VLM KV cache로 자체 failure를 예측하고 후보 행동을 선택하는 failure prediction 접근임. 주행 도메인에 한정됨.</td></tr>
<tr><td>35</td><td><a href='https://arxiv.org/abs/2612.04896'>PAT: A Local Physical Agent That Teaches Its Own VLA</a></td><td>66</td><td>9</td><td>VLA</td><td>계층 구조 안에서 VLA를 self-bootstrapping으로 학습하고 orchestrator를 로컬 VLM으로 distill함. 8개 벤치마크에서 성능 향상이나 시뮬레이션 중심임.</td></tr>
<tr><td>36</td><td><a href='https://arxiv.org/abs/2612.05265'>UniKey: Keypoints as a Unified Interface for Scalable Data Generation and Policy Learning</a></td><td>66</td><td>9</td><td>Manipulation</td><td>keypoint로 정책 모니터링과 motion planning을 통합해 실패 후 corrective data를 자동 수집함. failure recovery 주제에 맞고 sim-to-real 검증이 있음.</td></tr>
<tr><td>37</td><td><a href='https://arxiv.org/abs/2612.05631'>GuidedVTLA: Where Proactive Tactile Guidance Meets Reactive Tactile Refinement</a></td><td>66</td><td>9</td><td>VLA</td><td>촉각의 시간 동역학을 contact-stage 가이던스와 반응형 refinement로 나눠 쓰는 slow-fast VTLA임. 실로봇 두 플랫폼 검증이나 구조가 복합적임.</td></tr>
<tr><td>38</td><td><a href='https://arxiv.org/abs/2612.05756'>DexTacHIL-RL: Task-Constrained Human Intervention for Visuo-Tactile Dexterous Reinforcement Learning</a></td><td>66</td><td>9</td><td>Manipulation</td><td>1차원 progress 좌표로 손 동작을 정의해 사람 개입과 RL을 결합한 visuo-tactile dexterous 학습임. 실로봇 4개 과제에서 촉각 사용 시 43에서 90%로 오름.</td></tr>
<tr><td>39</td><td><a href='https://arxiv.org/abs/2612.06090'>SageVLA-A2: Zero-Shot Instruction Following with Unified Autoregressive Reasoning</a></td><td>66</td><td>9</td><td>VLA</td><td>18k시간 데이터로 추론, 미래 이미지, 행동을 통합 자기회귀 모델링한 embodied foundation model이며 zero-shot 과제 수행과 grasp 실패 복구를 보이고 공개함. 정량 비교는 초록에서 확인 불가임.</td></tr>
<tr><td>40</td><td><a href='https://arxiv.org/abs/2612.06185'>WAX: Grounding World-Action Representation for Cross-Embodiment Robot Learning</a></td><td>66</td><td>9</td><td>World Model</td><td>인간 10,000시간과 로봇 250시간 데이터로 공유 task-space 행동과 시각 동역학을 연결하는 cross-embodiment WAM임. 단계별 학습과 ablation이 갖춰져 있음.</td></tr>
<tr><td>41</td><td><a href='https://arxiv.org/abs/2612.04886'>Continual Imitation Learning in World Action Models: Understanding Forgetting Across Modules</a></td><td>66</td><td>8</td><td>World Model</td><td>WAM의 모듈별 forgetting을 분석하고 world model 예측으로 skill을 선택하는 replay-free continual IL을 제안함. 분석이 유용하나 LIBERO 시뮬레이션뿐임.</td></tr>
<tr><td>42</td><td><a href='https://arxiv.org/abs/2612.05284'>Robots Should Not Start Over</a></td><td>66</td><td>8</td><td>Embodied AI</td><td>과거 실행 경험을 memory agent가 재사용 가능한 지식으로 바꿔 frozen VLM에 제공함. robot memory 주제이며 실로봇 평가 포함이나 baseline 비교가 더 필요함.</td></tr>
<tr><td>43</td><td><a href='https://arxiv.org/abs/2612.05871'>GenesisPi: Bidirectional Attention and Multi-Teacher Distillation for Embodied Spatial Reasoning</a></td><td>66</td><td>7</td><td>Embodied AI</td><td>embodied spatial reasoning VLM에서 hybrid linear attention용 bidirectional primitive decoding과 multi-teacher distillation을 제안해 2.9배 속도 향상을 보임, 로봇 실험은 확인 불가.</td></tr>
<tr><td>44</td><td><a href='https://arxiv.org/abs/2612.04759'>Nostos: Towards Place Permanence in Interactive World Generation</a></td><td>66</td><td>6</td><td>World Model</td><td>projective memory로 revisit PSNR을 크게 올리는 place permanence 해법으로 world model memory와 연결됨. 게임과 CARLA 영상 평가에 한정됨.</td></tr>
<tr><td>45</td><td><a href='https://arxiv.org/abs/2612.04672'>Look or Wait: Dispersion-Gated Sensor Acquisition for Driving Vision-Language-Action Models</a></td><td>66</td><td>5</td><td>VLA</td><td>10B driving VLA의 sampling 분산으로 센서 추가 시점을 정하는 test-time 신호를 보이고 NAVSIM 복제까지 했으나 driving 위주임.</td></tr>
<tr><td>46</td><td><a href='https://arxiv.org/abs/2612.05022'>Diagnosis-Guided Recovery from Curriculum Stalls in Agentic Robot Reinforcement Learning</a></td><td>65</td><td>8</td><td>RL</td><td>RL이 정체된 지점을 milestone 기반으로 진단하고 reward를 수리하는 agentic 프레임워크로 failure diagnosis와 recovery 주제에 맞음. 초록에 수치 결과가 없음.</td></tr>
<tr><td>47</td><td><a href='https://arxiv.org/abs/2612.05206'>Dual-Channel Human Intervention Learning and Variable Residual Authority for Frozen-VLA Residual RL</a></td><td>64</td><td>9</td><td>VLA</td><td>frozen VLA의 residual RL에서 사람 개입을 actor, critic, 권한 한계 세 곳에 활용함. 실로봇 3개 과제에서 baseline을 앞서나 과제 수가 적음.</td></tr>
<tr><td>48</td><td><a href='https://arxiv.org/abs/2612.05844'>Efficient Online Robotic Reinforcement Learning with Explicit Manifold Alignment</a></td><td>64</td><td>9</td><td>RL</td><td>성공 궤적 manifold와의 거리로 실패 궤적의 정보량을 판단해 credit assignment를 개선함. 실로봇 HIL RL에서 개입 60.8에서 29.9%로 감소함.</td></tr>
<tr><td>49</td><td><a href='https://arxiv.org/abs/2612.06251'>GlimpseBC: Learning Saccadic Visual Policies from Global View Demonstrations</a></td><td>64</td><td>8</td><td>Manipulation</td><td>전체 시야 demonstration에서 어디를 볼지와 무엇을 할지를 함께 학습하는 saccadic BC로 계산량을 줄이면서 RoboMimic·Push-T 성능을 유지하나 시뮬레이션 한정이고 단순함.</td></tr>
<tr><td>50</td><td><a href='https://arxiv.org/abs/2612.05396'>WBench-Long: Benchmarking Interactive World Models from Minute to Hour</a></td><td>64</td><td>6</td><td>World Model</td><td>17개 world model을 1시간까지 평가해 spatial memory 실패 모드를 드러내는 benchmark로 가치 있으나 새 방법은 없음.</td></tr>
<tr><td>51</td><td><a href='https://arxiv.org/abs/2612.04832'>Flow Once, Act Many: Towards Zero-Step Flow Policies for Robot Manipulation</a></td><td>62</td><td>9</td><td>Manipulation</td><td>flow vector를 캐시해 재사용하는 zero-step flow policy로 추론 시간 약 55% 절감함. 실로봇 5개 과제 포함이나 효율 개선 위주임.</td></tr>
<tr><td>52</td><td><a href='https://arxiv.org/abs/2612.04911'>SimWorld as Policy: Reconstructed Worlds for Execution-Time Action Evaluation</a></td><td>62</td><td>9</td><td>World Model</td><td>재구성한 시뮬레이션에서 행동 후보를 평가하는 execution-time planning으로 frozen policy를 강화함. 성능은 높으나 구성 요소 설명이 불투명한 preview 성격임.</td></tr>
<tr><td>53</td><td><a href='https://arxiv.org/abs/2612.05117'>FWC-WAM: Learning Action-Relevant Perception from Future World Changes</a></td><td>62</td><td>9</td><td>World Model</td><td>미래 변화로 현재 attention을 감독해 추론 구조 변경 없이 WAM의 action perception을 개선함. LIBERO-Plus에서 상대 53.6% 향상이고 실로봇 포함임.</td></tr>
<tr><td>54</td><td><a href='https://arxiv.org/abs/2612.05221'>StriPE: A Phase-Aware Two-Stage Training Framework for Effective and Efficient Robotic Manipulation</a></td><td>62</td><td>9</td><td>VLA</td><td>transit와 contact phase를 SFT와 RL 양쪽에 연결해 정책 호출과 제어 step을 줄임. 실로봇 포함이나 구성 요소가 incremental함.</td></tr>
<tr><td>55</td><td><a href='https://arxiv.org/abs/2612.05650'>When Does a Small VLA Pay Off? A Controlled Study of SmolVLA and Diffusion Policy on PushT</a></td><td>62</td><td>8</td><td>VLA</td><td>SmolVLA와 Diffusion Policy를 PushT에서 통제 비교한 실증 연구로 시드·유의성 검정이 탄탄하나 단일 과제 시뮬레이션이라 novelty는 낮음.</td></tr>
<tr><td>56</td><td><a href='https://arxiv.org/abs/2612.04995'>ToolCraft: Learning State-Changing Manipulation Skills For Robotic Tool Use</a></td><td>62</td><td>8</td><td>Manipulation</td><td>반복되는 도구 사용 동작을 재사용 가능한 primitive와 skill space로 분해함. benchmark와 실로봇 일부 검증이 있어 formulation이 좋음.</td></tr>
<tr><td>57</td><td><a href='https://arxiv.org/abs/2612.05553'>World as Interface: Unlocking Frontier Agents for Embodied Navigation through Interactive 3D Worlds</a></td><td>62</td><td>8</td><td>Navigation</td><td>재구성한 3D 세계를 frontier agent가 조회하는 training-free navigation 인터페이스임. 여러 navigation 과제를 한 인터페이스로 다룸.</td></tr>
<tr><td>58</td><td><a href='https://arxiv.org/abs/2612.05833'>ADLIB: Agentic Motion Adaptation on Demand for Humanoid Loco-Manipulation with Improvised Behaviors</a></td><td>62</td><td>8</td><td>Manipulation</td><td>언제 추론할지와 조정할지를 분리한 humanoid loco-manipulation on-demand 추론 시스템임. 실로봇 시연이 있고 시뮬레이션 80.7%지만 시스템 구성이 복합적임.</td></tr>
<tr><td>59</td><td><a href='https://arxiv.org/abs/2612.04871'>Is One Unified Embedding Good Enough? Decoupling Tactile Representations via Physics-Oriented Expert Post-Training</a></td><td>62</td><td>7</td><td>Manipulation</td><td>물리 지향 low-rank expert로 촉각 표현을 분리해 roughness 7.5%, slip detection 13.3% 평균 향상을 보임. tactile 주제와 맞으나 실로봇은 없음.</td></tr>
<tr><td>60</td><td><a href='https://arxiv.org/abs/2612.06124'>PlanSimArt: Image-Grounded Structural Planning with a Multimodal Large Language Model for Simulation-Ready Articulated Asset Generation</a></td><td>62</td><td>7</td><td>Manipulation</td><td>단일 이미지에서 MLLM 구조 계획으로 URDF/MJCF 시뮬레이션용 articulated asset을 생성해 로봇 조작 데이터 생성에 쓸 수 있고 5배 적은 학습 비용을 보임.</td></tr>
<tr><td>61</td><td><a href='https://arxiv.org/abs/2612.04777'>WorldPrism: 3D Consistency for Video World Models via Bidirectional Cross-Space Verification</a></td><td>62</td><td>6</td><td>World Model</td><td>RL post-training과 양방향 geometry-flow reward로 video world model의 3D 일관성을 높임. 로봇 실험은 확인 불가함.</td></tr>
<tr><td>62</td><td><a href='https://arxiv.org/abs/2612.05412'>When Action History Overrides Vision: Understanding and Mitigating Late-Layer Copying in Multimodal Game Agents</a></td><td>62</td><td>6</td><td>VLA</td><td>VLA가 과거 action을 복사하는 late head를 인과 분석하고 LoRA로 완화해 Minecraft 폐루프 21/27로 올림. 로봇이 아닌 게임 환경임.</td></tr>
<tr><td>63</td><td><a href='https://arxiv.org/abs/2612.04928'>Learning Memory Update Policies for Streaming Video Understanding through Reinforcement Learning</a></td><td>62</td><td>5</td><td>Video</td><td>streaming 비디오용 memory update policy를 RL로 학습해 robot memory 주제와 연결됨.</td></tr>
<tr><td>64</td><td><a href='https://arxiv.org/abs/2612.06322'>Agentic Geometric Perception</a></td><td>62</td><td>5</td><td>3D Vision</td><td>코딩 agent가 test-time에 추론 절차 자체를 탐색하는 formulation으로 12개 과제에서 대부분 기존 최고 성능을 넘어 inference-time planning 관점이 새로우나 로봇 적용은 없음.</td></tr>
<tr><td>65</td><td><a href='https://arxiv.org/abs/2612.05023'>Learning Reusable Actions from Demonstrations via Sparse Coding</a></td><td>60</td><td>8</td><td>Manipulation</td><td>sparse coding으로 LoRA adapter 사전을 학습해 행동 component를 재조합함. 새 표현이 흥미로우나 초록에 실험 근거가 없음.</td></tr>
<tr><td>66</td><td><a href='https://arxiv.org/abs/2612.05187'>Why Reconstruction Hurts Driving: Minimal Sufficient World-Action Models via Action-Sensitive Bisimulation Flow Matching</a></td><td>60</td><td>7</td><td>World Model</td><td>주행 world-action model에서 reconstruction이 exogenous 정보를 키워 action 분산을 늘린다는 이론과 decoder-free bisimulation 대안이 새로우나 MetaDrive 시뮬레이션 평가임.</td></tr>
<tr><td>67</td><td><a href='https://arxiv.org/abs/2612.05088'>EgoWearGen: Egocentric Video Generation for Diverse Wearable Cameras from Third-Person Videos</a></td><td>60</td><td>6</td><td>Embodied AI</td><td>third-person 영상을 다양한 웨어러블 egocentric 영상으로 변환해 embodied 학습 데이터를 늘리는 접근임.</td></tr>
<tr><td>68</td><td><a href='https://arxiv.org/abs/2612.04834'>HiDi: Long-Horizon World Model Pretraining in High-Dimensional Semantic Space</a></td><td>60</td><td>5</td><td>World Model</td><td>768차원 DINOv2 공간에서 long-horizon driving world model을 학습해 효율과 semantics를 보이나 driving 한정임.</td></tr>
<tr><td>69</td><td><a href='https://arxiv.org/abs/2612.05238'>Localizing Temporal Errors in AI-Generated Videos via JEPA Predictive Inconsistency</a></td><td>60</td><td>5</td><td>Video</td><td>JEPA 예측 불일치로 생성 영상의 시간 오류를 reference 없이 찾아 world model 평가에 쓸만하나 경량 baseline 수준임.</td></tr>
<tr><td>70</td><td><a href='https://arxiv.org/abs/2612.06280'>IPE: Inverse Physics Engine for Video</a></td><td>60</td><td>5</td><td>Video</td><td>비디오에서 pixel 단위 물성을 feed-forward로 추정하고 counterfactual mid-training을 도입한 점이 참신하며 물리 이해 world model과 연결됨.</td></tr>
<tr><td>71</td><td><a href='https://arxiv.org/abs/2612.05173'>Online Planning for Continuous Robust POMDPs with Formal Guarantees</a></td><td>60</td><td>5</td><td>LG</td><td>초록 전문 확인: 연속 공간 robust POMDP에 최초 온라인 planner와 suboptimality 보장을 주는 이론 기여이며 실험은 초록에서 확인 불가임</td></tr>
<tr><td>72</td><td><a href='https://arxiv.org/abs/2612.04640'>The Inactivity Shortcut: Improving Physics Rewards and Metrics in Inference-Time Scaling for Video Generation</a></td><td>60</td><td>4</td><td>Video</td><td>best-of-N 물리 reward와 PhysicsIQ metric의 inactivity 편향을 진단하고 MTR로 교정해 world model 평가에 쓸만하나 영상 생성 범위임.</td></tr>
<tr><td>73</td><td><a href='https://arxiv.org/abs/2612.04926'>GRIPWorld: Interaction-Aware Robot World Modeling with Single-Pass Geometric Guidance</a></td><td>58</td><td>8</td><td>World Model</td><td>단일 pass depth 가이던스와 interaction 영역 supervision을 쓴 robot world model임. 정책 평가와 증강에 쓰나 구조 개선이 incremental함.</td></tr>
<tr><td>74</td><td><a href='https://arxiv.org/abs/2612.05148'>CARE-VLA: Context-Aware Retrieval of Execution Experience for Agentic VLA Planning</a></td><td>58</td><td>8</td><td>VLA</td><td>step 단위 실행 경험을 검색하는 training-free memory로 agentic VLA 계획을 개선함. 향상 폭이 3.6~8.1퍼센트포인트로 작고 시뮬레이션뿐임.</td></tr>
<tr><td>75</td><td><a href='https://arxiv.org/abs/2612.05666'>Thor2: Force-Aware Humanoid Whole-Body Control from Aligned Motion-Force Priors</a></td><td>58</td><td>8</td><td>Manipulation</td><td>동기화된 motion-force 데이터로 휴머노이드 force-aware 제어를 학습하고 G1 zero-shot sim-to-real을 보임. VLA 하위 제어로 쓰는 점은 좋으나 humanoid 제어 영역임.</td></tr>
<tr><td>76</td><td><a href='https://arxiv.org/abs/2612.06021'>Fast-RUA: Post-Training a Real-Time Robot-Use Agent</a></td><td>58</td><td>8</td><td>Embodied AI</td><td>오픈 모델 기반 robot-use agent를 3D 도구와 간결한 추론 RL로 실시간화함. LIBERO 88.76%이나 시스템 후학습 성격임.</td></tr>
<tr><td>77</td><td><a href='https://arxiv.org/abs/2612.06306'>DexNDF: Object-Aware Geometric Dexterous Hand Priors</a></td><td>58</td><td>8</td><td>Manipulation</td><td>cross-embodiment 물체 인식 distance field와 geodesic 샘플링으로 dexterous hand prior를 학습함. 수학적 구성은 새로우나 실제 로봇 검증은 초록에서 확인 불가임.</td></tr>
<tr><td>78</td><td><a href='https://arxiv.org/abs/2612.05648'>Evidence-Grounded Trajectory Diagnosis for Robot Harness Improvement</a></td><td>58</td><td>7</td><td>Embodied AI</td><td>4단계 failure trajectory 진단 워크플로로 failure diagnosis 주제에 맞음. 평가가 AI 리뷰 기반이고 방법이 프롬프트 파이프라인 성격임.</td></tr>
<tr><td>79</td><td><a href='https://arxiv.org/abs/2612.04993'>Homographic Navigation: Learning to Guide Planar Capture from a Single Reference Image</a></td><td>58</td><td>6</td><td>Navigation</td><td>기준 이미지로 카메라를 유도하는 homographic navigation이라는 새 formulation이 있음. active perception 성격임.</td></tr>
<tr><td>80</td><td><a href='https://arxiv.org/abs/2612.05040'>InterWeave: Bring Human-Object Interactions into 3D Scenes via Hierarchical Motion and Contact Generation</a></td><td>58</td><td>6</td><td>Embodied AI</td><td>scene 이동과 손-물체 접촉을 계층 motion으로 생성하는 HOSI 연구로 humanoid 데이터에 연결됨.</td></tr>
<tr><td>81</td><td><a href='https://arxiv.org/abs/2612.05638'>One Memory, Three Interfaces: Aligned Latent Codes for Shared World Memory and the Capacity-Interference Limit</a></td><td>58</td><td>6</td><td>World Model</td><td>하나의 latent memory를 생성, 질의, action 3개 interface가 공유하는 BindGram이며 이론 bound는 흥미로우나 검증은 주로 synthetic임.</td></tr>
<tr><td>82</td><td><a href='https://arxiv.org/abs/2612.05887'>What Does My Plan Change? Learning Plan-Conditioned Agent Responses from Matched Interventions</a></td><td>58</td><td>6</td><td>Embodied AI</td><td>ego plan에 따른 agent 반응을 matched intervention으로 학습하는 counterfactual 성격의 문제 설정이 좋으나 CARLA 시뮬레이션 주행 한정임.</td></tr>
<tr><td>83</td><td><a href='https://arxiv.org/abs/2612.05910'>X-Net: Generative Dense Correspondences for Ambiguity-Aware 6D Object Pose Distributions</a></td><td>58</td><td>6</td><td>3D Vision</td><td>dense correspondence 분포를 생성해 대칭·가림 모호성을 반영하는 6D pose 추정으로 manipulation의 pose 인식에 유용하고 BOP 결과도 강함.</td></tr>
<tr><td>84</td><td><a href='https://arxiv.org/abs/2612.04716'>AEGIS: Almost Surely Safe Offline Reinforcement Learning</a></td><td>58</td><td>6</td><td>RL</td><td>offline RL에서 almost-sure 안전 제약을 epigraph critic으로 다루고 diffusion policy를 안전 controller로 쓰며 humanoid locomotion도 평가하나 시뮬레이션임.</td></tr>
<tr><td>85</td><td><a href='https://arxiv.org/abs/2612.04799'>GEAR: Bridging the Planner-Actor Gap via Gradient-Aligned Policy Extraction</a></td><td>58</td><td>6</td><td>RL</td><td>hybrid MBRL의 planner-actor 불일치를 HJB 기반 gradient 정렬로 해결해 HumanoidBench에서 효율을 개선하나 시뮬레이션 중심임.</td></tr>
<tr><td>86</td><td><a href='https://arxiv.org/abs/2612.04959'>What to Cache for Consistent Autoregressive Video Generation</a></td><td>58</td><td>5</td><td>Video</td><td>autoregressive 비디오 생성의 KV cache 선택 문제를 다루며 world model memory와 연결됨.</td></tr>
<tr><td>87</td><td><a href='https://arxiv.org/abs/2612.05086'>Seoul World Model 2: Agentic Simulation of a Real City from Ground to Sky</a></td><td>58</td><td>5</td><td>World Model</td><td>실제 도시를 agent 방식으로 시뮬레이션하는 world model로 규모는 크나 robot 연결 간접적임.</td></tr>
<tr><td>88</td><td><a href='https://arxiv.org/abs/2612.05419'>InterPlay: Bridging Physical Simulation and Flexible Video Generation</a></td><td>58</td><td>5</td><td>Video</td><td>물리 simulator와 I2V를 연결해 물리적으로 그럴듯한 영상을 만드는 접근으로 world model 쪽과 연결됨.</td></tr>
<tr><td>89</td><td><a href='https://arxiv.org/abs/2612.06312'>Training Expressive Video Diffusion World Models from Scratch in Under 50 GPU Hours</a></td><td>58</td><td>5</td><td>World Model</td><td>50 GPU시간 미만으로 Minecraft autoregressive video diffusion world model을 처음부터 학습하는 효율 recipe이나 게임 도메인 한정임.</td></tr>
<tr><td>90</td><td><a href='https://arxiv.org/abs/2612.04706'>Memory Matters: A Diagnostic Memory Benchmark for Online 3D Reconstruction</a></td><td>56</td><td>5</td><td>3D Vision</td><td>online 3D reconstruction memory의 persistence, plasticity 등 4가지를 진단하는 benchmark로 robot memory 관점에서 유용하나 새 방법은 없음.</td></tr>
<tr><td>91</td><td><a href='https://arxiv.org/abs/2612.04828'>Your 3D Tracker Can Do Better Without Retraining</a></td><td>56</td><td>4</td><td>3D Vision</td><td>재학습 없이 3D tracker를 per-scene 최적화로 APD 6.5점까지 올리는 실용적 아이디어이나 tracking 범위임.</td></tr>
<tr><td>92</td><td><a href='https://arxiv.org/abs/2612.04581'>OrganizeIt: Compiling Generated Images into Tidy Tabletop Arrangements</a></td><td>55</td><td>8</td><td>Manipulation</td><td>생성 이미지를 arrangement program으로 컴파일해 정돈 과제를 수행함. 데이터셋과 실로봇이 있으나 평가는 VLM judge 중심임.</td></tr>
<tr><td>93</td><td><a href='https://arxiv.org/abs/2612.04728'>EgoArt: Learning 3D Articulation Affordances from Egocentric Human Interaction Videos</a></td><td>55</td><td>8</td><td>Manipulation</td><td>egocentric 영상에서 3D articulation affordance를 학습하는 방식으로 라벨 부족을 완화함. 로봇 실험은 확인되지 않음.</td></tr>
<tr><td>94</td><td><a href='https://arxiv.org/abs/2612.04919'>Post-Grasp Retrieval in Cluttered Scenes via Zero-Shot VLM-guided Spatial Reasoning and Active Perception</a></td><td>55</td><td>8</td><td>Manipulation</td><td>VLM과 active perception으로 grasp 후 retrieval 방향을 고르는 zero-shot 접근임. 교란 감소가 확인되고 실로봇 포함이나 범위가 좁음.</td></tr>
<tr><td>95</td><td><a href='https://arxiv.org/abs/2612.04960'>FINEST: A Benchmark for Submillimeter Robotic Insertion with Exploratory Demonstrations and Force Feedback</a></td><td>55</td><td>8</td><td>Manipulation</td><td>탐색 demonstration과 force feedback의 효과를 분리 평가하는 submillimeter 삽입 benchmark임. 결론이 명확하고 실로봇에서도 확인함.</td></tr>
<tr><td>96</td><td><a href='https://arxiv.org/abs/2612.05027'>PEACH: Grasping Fast, Accelerating Objects with a VLA and High-Speed Vision</a></td><td>55</td><td>8</td><td>VLA</td><td>고속 비전과 motion feature로 빠르게 움직이는 물체를 VLA가 잡도록 함. 시뮬레이션 예비 결과뿐이고 실로봇은 계획 단계임.</td></tr>
<tr><td>97</td><td><a href='https://arxiv.org/abs/2612.05107'>HandoffSelect: External Skill Retrieval and World-Model-Guided Selection for Robotic Manipulation</a></td><td>55</td><td>8</td><td>World Model</td><td>world model 비디오 preview로 경쟁하는 외부 skill 중 하나를 고르는 접근임. 시뮬레이션 단일 과제 위주이고 수치 개선이 작음.</td></tr>
<tr><td>98</td><td><a href='https://arxiv.org/abs/2612.05803'>Cosmos as a Few-Shot Robot Learner</a></td><td>55</td><td>8</td><td>World Model</td><td>고정한 Cosmos world model 표현을 few-shot BC에 쓰는 readout 분석임. 어디서 읽을지에 대한 정보는 유용하나 시뮬레이션이고 새 방법은 아님.</td></tr>
<tr><td>99</td><td><a href='https://arxiv.org/abs/2612.05836'>Beyond Motion Execution: Benchmarking Embodied Agents on Wet-Lab Operations and Procedures</a></td><td>55</td><td>8</td><td>Manipulation</td><td>액체 이동 등 상태 결합을 포함한 wet-lab 이중팔 benchmark로 VLA/WAM을 평가함. benchmark 기여 중심임.</td></tr>
<tr><td>100</td><td><a href='https://arxiv.org/abs/2612.04844'>ViTAE: Towards Bridging the Visual-Tactile Gap Through Cross-Prompted Context Prediction</a></td><td>55</td><td>7</td><td>Manipulation</td><td>visual-tactile MAE에 cross-prompted prediction을 더한 표현 학습으로 성능은 competitive 수준에 그치고 실로봇 검증은 없음.</td></tr>
<tr><td>101</td><td><a href='https://arxiv.org/abs/2612.04906'>TachinPose-VET: Egocentric 3D Hand Tracking with Vision, Electromagnetic, and Tactile Sensing</a></td><td>55</td><td>7</td><td>Manipulation</td><td>vision, EM, tactile 결합 egocentric 손 추적 시스템으로 robot 데이터 수집에 쓸 수 있음.</td></tr>
<tr><td>102</td><td><a href='https://arxiv.org/abs/2612.05294'>Zero-Tracker: Enabling Zero-Shot Cross-Embodiment Whole-Body Tracking via Dual-Space Jacobian Transformers</a></td><td>55</td><td>7</td><td>Embodied AI</td><td>Jacobian 이중 공간 Transformer로 휴머노이드 cross-embodiment 추적을 수행함. 시뮬레이션 33종 평가이며 아이디어는 흥미로우나 실로봇 근거는 확인되지 않음.</td></tr>
<tr><td>103</td><td><a href='https://arxiv.org/abs/2612.05318'>Taming First-Order Gradients in Differentiable World Models for Agile Humanoid Control</a></td><td>55</td><td>7</td><td>World Model</td><td>미분 가능 world model 제어의 gradient 왜곡 세 가지를 보정해 학습 효율을 높임. 시뮬레이션 기반의 알고리즘 개선임.</td></tr>
<tr><td>104</td><td><a href='https://arxiv.org/abs/2612.05398'>NavBrain-VLN: A Self-Evolving and Collaborative System for Vision-Language Navigation</a></td><td>55</td><td>7</td><td>Navigation</td><td>self-evolving 학습과 VLM 협업 추론을 결합한 VLN 시스템임. R2R-CE 79.3%와 실로봇 86.7%이나 구성 요소가 많은 시스템형임.</td></tr>
<tr><td>105</td><td><a href='https://arxiv.org/abs/2612.06297'>RoboLINE: Learning Interaction-Aware Navigation from Egocentric Human Videos</a></td><td>55</td><td>7</td><td>Navigation</td><td>1인칭 영상에서 말하는 사람을 향해 바라보며 이동하는 interaction-aware navigation을 새로 정의함. 시스템이 복합적이고 실험 근거는 초록에서 제한적임.</td></tr>
<tr><td>106</td><td><a href='https://arxiv.org/abs/2612.05986'>ABot-World-0.5: Reliable Physical Intelligence via Scaling</a></td><td>55</td><td>6</td><td>World Model</td><td>action-conditioned world model의 물리 신뢰도 scaling을 다룬 기술 리포트로 규모 중심이며 로봇 policy 활용 근거는 약함.</td></tr>
<tr><td>107</td><td><a href='https://arxiv.org/abs/2612.05279'>FlowForce: Hand Contact Force Estimation from Surface Electromyography via Conditional Flow Matching</a></td><td>55</td><td>6</td><td>Manipulation</td><td>초록 전문 확인: sEMG 접촉력을 flow matching으로 확률 추정하며 공개 벤치 3개에서 sEMG 기준선과 카메라 보조 기준선까지 앞서나 센싱 연구 성격이 강함</td></tr>
<tr><td>108</td><td><a href='https://arxiv.org/abs/2612.06201'>RealRecon: Learning 3D Reconstruction on Real-World Data</a></td><td>55</td><td>5</td><td>3D Vision</td><td>teacher-student로 실제 스캔 데이터에서 scene 단위 생성적 3D 복원을 학습해 real data 사용 문제를 해결한 설정이 좋으나 로봇 직접 적용은 약함.</td></tr>
<tr><td>109</td><td><a href='https://arxiv.org/abs/2612.06223'>Scaling Laws for End-to-End LeVJEPA Pretraining: Compute- and Data-Efficient Representation Learning</a></td><td>55</td><td>5</td><td>Video</td><td>video JEPA scaling law를 조작 과제까지 연결했으나 분석 위주라 직접 기여는 제한적임.</td></tr>
<tr><td>110</td><td><a href='https://arxiv.org/abs/2612.05472'>Reading Point Tracks from Frozen Video Diffusion Transformers</a></td><td>55</td><td>4</td><td>Video</td><td>frozen video diffusion에서 point track을 읽어내는 readout 설계로 흥미로운 분석임.</td></tr>
<tr><td>111</td><td><a href='https://arxiv.org/abs/2612.06169'>FastLVU: Fast Long-Video Understanding via Parametric Memory Retrieval</a></td><td>55</td><td>4</td><td>Video</td><td>parametric memory와 hypernetwork로 long-video QA의 frame 선택을 10.3배 가속한 효율적 메모리 설계로 robot memory와 간접 연결됨.</td></tr>
<tr><td>112</td><td><a href='https://arxiv.org/abs/2612.06293'>Not All Tokens Are Worth Seeing: The Role of Background Tokens in Object-Centric Video Reasoning</a></td><td>55</td><td>4</td><td>Video</td><td>object-centric 비디오 추론에서 배경 token의 역할을 분석하고 halo token pruning을 제안해 counterfactual·물리 QA를 다루나 합성 벤치마크 중심임.</td></tr>
<tr><td>113</td><td><a href='https://arxiv.org/abs/2612.04859'>Does Inference-Time Reasoning Really Improve Video Understanding?</a></td><td>55</td><td>3</td><td>Video</td><td>inference-time reasoning이 영상 이해를 실제로 개선하는지 검증하는 분석 논문으로 유용함.</td></tr>
<tr><td>114</td><td><a href='https://arxiv.org/abs/2612.04937'>ArticuLatent: Grounding Articulation in Generative Latent Space</a></td><td>54</td><td>5</td><td>3D Vision</td><td>3D generator latent로 articulation을 grounding해 18K 학습 asset만으로 우수하고 실제 scan에 전이함. articulated object 이해에 유용함.</td></tr>
<tr><td>115</td><td><a href='https://arxiv.org/abs/2612.04817'>Wand3D: Arm-as-Wand Calibration and Canonical 3D Lifting for Camera-Transferable Robot Manipulation</a></td><td>52</td><td>8</td><td>Manipulation</td><td>카메라 이동 시 정책 재사용을 위한 자가 보정과 canonical 3D grid 표현이 실용적임. 시뮬레이션 위주 검증임.</td></tr>
<tr><td>116</td><td><a href='https://arxiv.org/abs/2612.05002'>Lower Cost, Better Actions: ManipISA for Open-Weight Robot Agents</a></td><td>52</td><td>8</td><td>Embodied AI</td><td>저비용 LLM 에이전트에 action semantics 실행층을 붙여 RoboDojo에서 경쟁력 있는 성능을 냄. 시스템 구성 성격이 강함.</td></tr>
<tr><td>117</td><td><a href='https://arxiv.org/abs/2612.05026'>HuGEM: A Humanoid Manipulation Dataset with Paired Goal- and Execution-Level Instructions</a></td><td>52</td><td>8</td><td>VLA</td><td>목표/실행 수준 지시를 쌍으로 갖춘 휴머노이드 실로봇 데이터셋(33k)임. 데이터 기여 중심이나 지시 따름 구분 분석이 유용함.</td></tr>
<tr><td>118</td><td><a href='https://arxiv.org/abs/2612.05069'>CAMEO: Context-Aware Multimodal End-to-End Optimal Control</a></td><td>52</td><td>7</td><td>Manipulation</td><td>학습한 목적함수를 model-based solver에 넣는 sampling 최적 제어로 LIBERO와 주행에 적용함. 방법은 새로우나 성능 근거가 약함.</td></tr>
<tr><td>119</td><td><a href='https://arxiv.org/abs/2612.05063'>Distributional Estimation of 3D Object Orientation</a></td><td>52</td><td>6</td><td>3D Vision</td><td>대칭 물체 방향의 모호성을 분포로 추정해 pose estimation과 grasping에 연결되는 formulation임.</td></tr>
<tr><td>120</td><td><a href='https://arxiv.org/abs/2612.05240'>Trustworthy and Efficient Map-Free LiDAR Localization via Scan-Pose Alignment and Flow-Matching</a></td><td>52</td><td>6</td><td>Navigation</td><td>map-free LiDAR 재위치추정에서 localization 실패를 검출하는 confidence 추정을 다룸.</td></tr>
<tr><td>121</td><td><a href='https://arxiv.org/abs/2612.04747'>EgoPVA: When and Where Must We Look? Benchmarking Precise Visual Attention on Egocentric AI Glasses</a></td><td>52</td><td>5</td><td>Embodied AI</td><td>egocentric 정밀 시각 주의 benchmark로 manipulation 시 어디를 볼지 문제와 연결되나 dataset 기여임.</td></tr>
<tr><td>122</td><td><a href='https://arxiv.org/abs/2612.05911'>SLAM3R-V2: Globally Consistent Dense SLAM from Monocular RGB Videos</a></td><td>52</td><td>5</td><td>3D Vision</td><td>feed-forward dense SLAM에 loop closure 모듈 G2C를 넣어 drift를 줄인 SLAM3R 후속이며 incremental하나 로봇 매핑에 쓸모 있음.</td></tr>
<tr><td>123</td><td><a href='https://arxiv.org/abs/2612.06101'>Decodable, Not Transferable: Latent Actions Across Worlds</a></td><td>52</td><td>5</td><td>World Model</td><td>latent action model의 action 정보가 환경 간에 transfer되지 않음을 보인 분석으로 질문은 좋으나 게임 데이터 중심이고 규모가 작은 workshop 수준임.</td></tr>
<tr><td>124</td><td><a href='https://arxiv.org/abs/2612.06233'>CADRoom3D: One Image, Shared Geometry, Structured Rooms</a></td><td>52</td><td>5</td><td>3D Vision</td><td>단일 이미지에서 CAD 객체와 방 구조를 feed-forward로 복원하며 ScanNet 정렬 정확도를 21.0%에서 35.4%로 올림, scene 이해에 유용하나 로봇 직접 실험은 없음.</td></tr>
<tr><td>125</td><td><a href='https://arxiv.org/abs/2612.04592'>BeliefTAP: Point Tracking under Identity Ambiguity with a Tracker-Agnostic Learnable Belief Filter</a></td><td>52</td><td>4</td><td>CV</td><td>point tracking의 identity ambiguity를 belief로 다루는 formulation은 괜찮고 manipulation tracking에 응용 가능함.</td></tr>
<tr><td>126</td><td><a href='https://arxiv.org/abs/2612.04679'>The Clock Is the Label: Learning Procedural Representations from Instructional Video</a></td><td>52</td><td>4</td><td>Video</td><td>상대 시간만으로 절차 표현을 학습해 EgoPER step retrieval mAP를 43.7에서 64.1로 올리고 조립 영역에 전이하나 로봇 실험은 없음.</td></tr>
<tr><td>127</td><td><a href='https://arxiv.org/abs/2612.06207'>Diffusion-Based View Synthesis Revisited</a></td><td>52</td><td>3</td><td>Video</td><td>frozen video diffusion을 최소 conditioning으로 NVS에 적응해 650 GPU시간으로 좋은 결과를 내는 recipe이며 로봇 관련 약함.</td></tr>
<tr><td>128</td><td><a href='https://arxiv.org/abs/2612.06319'>Learning to Learn Experiential Knowledge</a></td><td>52</td><td>3</td><td>NLP</td><td>초록 전문 확인: 후속 과제 보상으로 notebook 갱신 정책을 RL 학습해 AppWorld, ALFWorld, MiniGrid에서 33.6에서 53.8로 올림, memory 주제와 닿으나 LLM agent 한정임</td></tr>
<tr><td>129</td><td><a href='https://arxiv.org/abs/2612.04860'>QLIMB: End-to-End Whole-Body Control for Quadruped Loco-Manipulation and Balance on Complex Terrains</a></td><td>50</td><td>8</td><td>Manipulation</td><td>소형 사족 manipulator의 whole-body 제어를 latent belief mixing으로 통합하고 실로봇 검증함. 제어 중심 개선임.</td></tr>
<tr><td>130</td><td><a href='https://arxiv.org/abs/2612.05230'>CLOSURE-VLA: Narrow Visual States for Efficient Robot Policies</a></td><td>50</td><td>8</td><td>VLA</td><td>visual token 일부를 narrow state로 처리해 VLA 추론을 1.3배 가속하고 성공률 손실은 작음. 효율 개선 위주임.</td></tr>
<tr><td>131</td><td><a href='https://arxiv.org/abs/2612.04822'>UA-WMP: Uncertainty-Aware World Models toward Robust Perceptive Legged Locomotion over Challenging Terrains</a></td><td>50</td><td>7</td><td>World Model</td><td>world model 기반 보행에 depth 불확실성을 도입한 개선이며 incremental함. 3DGS 재구성 환경 평가는 장점임.</td></tr>
<tr><td>132</td><td><a href='https://arxiv.org/abs/2612.05191'>MotionRelay: Real-Time Generation and Continuous Execution of Long-Horizon Humanoid Motions</a></td><td>50</td><td>7</td><td>Embodied AI</td><td>휴머노이드 모션 생성과 추적을 동시에 진행하는 온라인 프레임워크이며 G1 실기 시연 포함임. 시스템 엔지니어링 성격임.</td></tr>
<tr><td>133</td><td><a href='https://arxiv.org/abs/2612.05391'>SayCan+: Equip Your Buddy Assistant with Human Commonsense and Social Knowledge</a></td><td>50</td><td>6</td><td>Embodied AI</td><td>물리 세계 보조 agent에 상식과 사회 지식을 넣는 SayCan 확장으로 평가 범위는 확인 불가함.</td></tr>
<tr><td>134</td><td><a href='https://arxiv.org/abs/2612.05163'>From Visual Questions to Execution: Learning Embodied Agents via Evidence-Grounded Agentic Post-Training</a></td><td>50</td><td>6</td><td>Embodied AI</td><td>코드 harness와 agentic RL로 VLM의 증거 사용 능력을 학습함. 시각 질의응답 중심이고 로봇 제어와의 거리가 있음.</td></tr>
<tr><td>135</td><td><a href='https://arxiv.org/abs/2612.06159'>RoboMo: Bridging Humanoid Motion Generation and Whole-Body Dynamics via a Motion-Tracker-Guided Differentiable World Model</a></td><td>50</td><td>6</td><td>World Model</td><td>휴머노이드 모션 생성을 미분 가능 world model과 tracker 피드백으로 물리적으로 보정함. 모션 생성 위주이며 manipulation과 거리가 있음.</td></tr>
<tr><td>136</td><td><a href='https://arxiv.org/abs/2612.04966'>Feature-Mesh: Semantic Mesh Reconstruction for Open-Vocabulary 3D Segmentation within One Minute</a></td><td>50</td><td>5</td><td>3D Vision</td><td>open-vocabulary 3D segmentation을 optimization 없이 feed-forward로 수행해 semantic mapping에 유용함.</td></tr>
<tr><td>137</td><td><a href='https://arxiv.org/abs/2612.05011'>ArtField: Novel View Synthesis with Articulated Motion via Implicit Neural Representations</a></td><td>50</td><td>5</td><td>3D Vision</td><td>articulated 물체 NVS를 INR로 모델링해 articulation 이해에 연결됨.</td></tr>
<tr><td>138</td><td><a href='https://arxiv.org/abs/2612.05416'>UniCORN: Unified Vision-Centric 4D Occupancy Forecasting and ReasoNing for Autonomous Driving</a></td><td>50</td><td>5</td><td>World Model</td><td>driving 4D occupancy forecasting과 reasoning을 통합하나 driving 특화임.</td></tr>
<tr><td>139</td><td><a href='https://arxiv.org/abs/2612.06016'>Reason the Scene, Reconstruct the Space, Render the Unseen: TinkerCube for Spatial Intelligence</a></td><td>50</td><td>5</td><td>Multimodal</td><td>공간 추론, geometry 예측, view synthesis를 통합한 MoT 모델로 embodied spatial reasoning과 닿으나 통합 엔지니어링 성격이고 로봇 실험은 없음.</td></tr>
<tr><td>140</td><td><a href='https://arxiv.org/abs/2612.06237'>QAPT: Question-Aware Path Tracing for Vision-Language Models</a></td><td>50</td><td>5</td><td>Multimodal</td><td>VLM이 critic으로 쓰이는 embodied 루프에서 질문 인지형 path tracing으로 샘플을 줄이는 효율화 아이디어이며 합성 VQA 중심임.</td></tr>
<tr><td>141</td><td><a href='https://arxiv.org/abs/2612.04715'>4Sight: Feed-Forward 4D Reconstruction in the Dark</a></td><td>50</td><td>4</td><td>3D Vision</td><td>저조도 feed-forward 4D reconstruction으로 pose와 tracking 견고성을 다룸. 실험은 benchmark 위주임.</td></tr>
<tr><td>142</td><td><a href='https://arxiv.org/abs/2612.04915'>Wayfarer: Expanding Explorable 3D Worlds via Consistency-Driven Image Generation</a></td><td>50</td><td>4</td><td>3D Vision</td><td>training-free 3DGS world 확장으로 생성 위주이며 로봇과 간접 연결임.</td></tr>
<tr><td>143</td><td><a href='https://arxiv.org/abs/2612.05097'>Non-Equilibrium Steady State Flow Model</a></td><td>50</td><td>4</td><td>Generative</td><td>NessFlow라는 새 생성 paradigm으로 world model 롤아웃 효율을 높인다고 주장하나 fidelity는 competitive 수준임.</td></tr>
<tr><td>144</td><td><a href='https://arxiv.org/abs/2612.05243'>StreamOcc: 4D Gaussian Splatting for Stream Occupancy Forecasting</a></td><td>50</td><td>4</td><td>World Model</td><td>4D Gaussian splatting으로 occupancy를 forecasting해 driving world model 표현 측면에서 참신함.</td></tr>
<tr><td>145</td><td><a href='https://arxiv.org/abs/2612.05289'>Act like Humans: Building Proactive Response Ability of Video Multimodal Large Language Models via Training-free Information Estimation</a></td><td>50</td><td>4</td><td>Video</td><td>online 영상 MLLM의 선제적 응답 능력을 다루어 embodied 상호작용 agent에 연결됨.</td></tr>
<tr><td>146</td><td><a href='https://arxiv.org/abs/2612.05906'>More Than One Way to Crack an Egg: Manner-Conditioned Egocentric Video Generation of Everyday Actions</a></td><td>50</td><td>4</td><td>Video</td><td>행동 수행 방식(manner)을 조건으로 하는 egocentric 비디오 생성 과제와 inversion을 제안한 새 문제 설정이나 평가가 MLLM judge 중심이고 로봇 직접 연결은 약함.</td></tr>
<tr><td>147</td><td><a href='https://arxiv.org/abs/2612.04585'>Probing Pretrained Image Generators for Universal Vision Tasks</a></td><td>50</td><td>3</td><td>Generative</td><td>이미지 생성기를 범용 vision task로 probing하는 분석은 흥미로우나 로봇과 거리 있음.</td></tr>
<tr><td>148</td><td><a href='https://arxiv.org/abs/2612.04781'>AnySpaceTime: Feed-Forward Spacetime Novel View Synthesis from Arbitrary Observations</a></td><td>50</td><td>3</td><td>3D Vision</td><td>feed-forward 시공간 NVS로 일반화는 좋으나 NVS benchmark 위주임.</td></tr>
<tr><td>149</td><td><a href='https://arxiv.org/abs/2612.05546'>Constrained Search Spaces for Cost-Efficient Video Understanding Harnesses</a></td><td>50</td><td>3</td><td>Video</td><td>고정 VLM 주위 skill graph 탐색 공간으로 영상 이해 비용을 줄이는 접근임.</td></tr>
<tr><td>150</td><td><a href='https://arxiv.org/abs/2612.04462'>LOCAL: Local-Curvature Advantage Logit Regression for Scalable Policy Optimization</a></td><td>50</td><td>3</td><td>RL</td><td>NPG와 PMD의 state-dependent offset을 분석해 logit regression 정책 최적화로 정리한 이론적 기여가 있으나 Atari·LLM 중심이고 로봇 직접 관련 약함.</td></tr>
<tr><td>151</td><td><a href='https://arxiv.org/abs/2612.05783'>The True Teacher Is Data: Matching Diffusion Rollouts to Data Distributions</a></td><td>50</td><td>2</td><td>CV</td><td>teacher 없이 데이터만으로 diffusion rollout 분포를 맞추는 post-training으로 생성모델 방법론 면에서 참신하나 로봇 연결은 약함.</td></tr>
<tr><td>152</td><td><a href='https://arxiv.org/abs/2612.06007'>DriveZip: Geometry- and Semantics-Guided Visual Token Compression for Driving Vision-Language-Action Models</a></td><td>48</td><td>5</td><td>VLA</td><td>자율주행 VLA용 visual token 압축으로 NAVSIM 점수 95.2% 유지와 1.3~1.6배 가속을 보였으나 efficient inference 엔지니어링 성격이 강함.</td></tr>
<tr><td>153</td><td><a href='https://arxiv.org/abs/2612.06279'>HeSIV: Heterogeneous System Identification from Videos</a></td><td>48</td><td>4</td><td>3D Vision</td><td>입자별 material code를 쓰는 비디오 기반 이종 물성 system identification이며 변형체 조작에 닿으나 합성 벤치마크 중심임.</td></tr>
<tr><td>154</td><td><a href='https://arxiv.org/abs/2612.04905'>GAMMA: A Feed-Forward 4D Gaussian Reconstruction Model for Novel View Synthesis of Monocular Videos</a></td><td>48</td><td>3</td><td>3D Vision</td><td>monocular 비디오에서 feed-forward 4D Gaussian 재구성으로 유용하나 incremental함.</td></tr>
<tr><td>155</td><td><a href='https://arxiv.org/abs/2612.06304'>MINDI: The Missing Instance Dimension in Visual Foundation Models</a></td><td>48</td><td>3</td><td>CV</td><td>foundation model backbone에 instance 판별력을 넣는 representation 학습이며 object-centric 표현과 간접 연결됨.</td></tr>
<tr><td>156</td><td><a href='https://arxiv.org/abs/2612.05129'>Mem-$\infty$: Test-time Evolving Memory Embedding Models</a></td><td>48</td><td>2</td><td>NLP</td><td>test-time에 진화하는 memory embedding 모델로 agent 장기 기억을 end-to-end로 학습하는 아이디어가 있으나 텍스트 대화 벤치마크 한정임.</td></tr>
<tr><td>157</td><td><a href='https://arxiv.org/abs/2612.06161'>NetHack+: A Configurable Environment for Long-Horizon Agent Research</a></td><td>47</td><td>2</td><td>RL</td><td>초록 전문 확인: 체크포인트 기반 탐색 PAE가 단일 생애 대비 8.6배 향상을 보이나 게임 환경 인프라 위주여서 robotics 연결은 약함</td></tr>
<tr><td>158</td><td><a href='https://arxiv.org/abs/2612.05940'>MosaicAttention: Dual-Pooled Sparse Attention for Accelerating Multi-View 3D Geometry Transformers</a></td><td>46</td><td>3</td><td>3D Vision</td><td>multi-view geometry transformer용 sparse attention으로 최대 2.81배 가속하는 효율화 작업이며 incremental함.</td></tr>
<tr><td>159</td><td><a href='https://arxiv.org/abs/2612.04702'>Teaching Robots to Grasp Unknown Objects using Foundation Models and Quality-Diversity Algorithms</a></td><td>45</td><td>8</td><td>Manipulation</td><td>SAM 계열 foundation model과 QD grasp를 조합한 모듈 파이프라인이며 30개 물체 92.8%로 성능은 좋으나 참신성은 제한적임.</td></tr>
<tr><td>160</td><td><a href='https://arxiv.org/abs/2612.04842'>Learning Visual Navigation Policies through Differentiable Motion Prediction</a></td><td>45</td><td>7</td><td>Navigation</td><td>미분 가능한 motion predictor로 사족보행 시각 navigation policy를 학습함. 개선 폭이 작고(92.9에서 95.2%) 실로봇 배포는 포함됨.</td></tr>
<tr><td>161</td><td><a href='https://arxiv.org/abs/2612.04982'>Learning Spatial Representations with Distance Fields for Diffusion-Based Local Navigation</a></td><td>45</td><td>7</td><td>Navigation</td><td>distance field BEV와 collision-energy 정규화를 diffusion navigation에 넣은 module 추가형 개선임.</td></tr>
<tr><td>162</td><td><a href='https://arxiv.org/abs/2612.06255'>Cluster-Robust Information Fusion for RGB-D Gaussian Splatting SLAM in Degenerate Scenes</a></td><td>45</td><td>6</td><td>3D Vision</td><td>3DGS SLAM의 degenerate 장면에서 cluster-robust 정보 보정으로 ATE를 줄인 tracking 개선이며 incremental함.</td></tr>
<tr><td>163</td><td><a href='https://arxiv.org/abs/2612.06259'>Language to Co-Design (L2D): Towards Self Evolving Robots</a></td><td>45</td><td>6</td><td>Embodied AI</td><td>언어로 로봇 형태와 컨트롤러를 공동 설계하는 training-free 프레임워크임. 범위는 넓으나 실제 하드웨어 검증이 2개 과제임.</td></tr>
<tr><td>164</td><td><a href='https://arxiv.org/abs/2612.05796'>Ego Hands&#x27; Last Exam</a></td><td>45</td><td>5</td><td>CV</td><td>egocentric 손 자세 라벨 품질 벤치마크로 human video 기반 로봇 데이터에 쓸모는 있으나 benchmark 기여 위주임.</td></tr>
<tr><td>165</td><td><a href='https://arxiv.org/abs/2612.04935'>PingParty: Real-Time Coordination of Embodied Agent Teams</a></td><td>45</td><td>5</td><td>Embodied AI</td><td>실시간 embodied 팀 협업 벤치마크로 주제와 맞으나 benchmark 위주임</td></tr>
<tr><td>166</td><td><a href='https://arxiv.org/abs/2612.05199'>SARe++: Appearance-Aware 3D Fragment Reassembly with Online Diffusion Reinforcement</a></td><td>45</td><td>4</td><td>3D Vision</td><td>외관을 쓰는 3D fragment reassembly에 diffusion RL을 적용해 assembly 과제와 연결되나 특수 과제임.</td></tr>
<tr><td>167</td><td><a href='https://arxiv.org/abs/2612.05201'>Similarity Is Not Recurrence: Self-Normalized Occupancy Routing for Continual Offline Navigation</a></td><td>45</td><td>4</td><td>RL</td><td>continual offline RL 라우팅 규칙으로 RL 주제이나 navigation 장난감 설정 위주임</td></tr>
<tr><td>168</td><td><a href='https://arxiv.org/abs/2612.04416'>Objev: A Unified Object-Centric Decision Model</a></td><td>45</td><td>3</td><td>Multimodal</td><td>object 단위 결정을 통합하는 모델로 grounding에 쓸만하나 incremental임.</td></tr>
<tr><td>169</td><td><a href='https://arxiv.org/abs/2612.04970'>Adapting SAM2 for Video Amodal Segmentation with Self-Guided Temporal Propagation</a></td><td>45</td><td>3</td><td>CV</td><td>SAM2를 amodal segmentation에 적용해 가려진 물체 인식에 쓸 수 있으나 incremental함.</td></tr>
<tr><td>170</td><td><a href='https://arxiv.org/abs/2612.05610'>Generate, Track, Match (GTM): Zero-Shot 3D Shape Correspondence via Video Generation</a></td><td>45</td><td>3</td><td>3D Vision</td><td>비디오 생성 prior로 비강체 3D 대응을 zero-shot 추정하는 참신한 접근임.</td></tr>
<tr><td>171</td><td><a href='https://arxiv.org/abs/2612.05662'>CoReSplat: Coverage-Aware Scaffold Refinement for Feed-Forward 3D Gaussian Splatting</a></td><td>45</td><td>3</td><td>3D Vision</td><td>feed-forward 3DGS의 query 배치·attention 개선으로 PSNR 소폭 향상한 incremental 작업임.</td></tr>
<tr><td>172</td><td><a href='https://arxiv.org/abs/2612.06017'>Point Clustering Encoders</a></td><td>45</td><td>3</td><td>3D Vision</td><td>decoder 없는 point cloud encoder와 reversible attention pooling으로 파라미터 효율을 낸 3D 표현 학습이며 로봇 직접 관련 약함.</td></tr>
<tr><td>173</td><td><a href='https://arxiv.org/abs/2612.05882'>Who Stole My Gravity? Probing Frontier Models Beyond Conventional Play</a></td><td>45</td><td>3</td><td>Embodied AI</td><td>초록 전문 확인: 세계 dynamics 반사실 변화에서의 적응 실패를 진단하는 벤치마크로 인간과 격차를 보이나 게임 기반이며 벤치마크 위주임</td></tr>
<tr><td>174</td><td><a href='https://arxiv.org/abs/2612.04778'>Chain-of-Multimodal-Thought: Interleaved Textual and Latent Visual Reasoning</a></td><td>45</td><td>2</td><td>Multimodal</td><td>텍스트와 latent visual reasoning을 섞은 CoT로 일반 multimodal 개선임.</td></tr>
<tr><td>175</td><td><a href='https://arxiv.org/abs/2612.04946'>Predict the Product, Not the Observation: Product-Level World Models for Coding Agents</a></td><td>45</td><td>2</td><td>World Model</td><td>초록 전문 확인: 제품 수준 예측을 추론에 내재화해 SWE 과제 성공률을 7.7~10.4pp 올리나 코딩 agent 한정임</td></tr>
<tr><td>176</td><td><a href='https://arxiv.org/abs/2612.06003'>Towards Training Your Language Flow Model from Scratch</a></td><td>45</td><td>0</td><td>NLP</td><td>language flow model 학습 recipe로 scale 있으나 robotics 연결 없음</td></tr>
<tr><td>177</td><td><a href='https://arxiv.org/abs/2612.06301'>Agentic Policies: A Tutorial</a></td><td>42</td><td>7</td><td>Embodied AI</td><td>agentic policy 설계 튜토리얼로 정리 가치는 있으나 새 방법과 실험 결과가 없음.</td></tr>
<tr><td>178</td><td><a href='https://arxiv.org/abs/2612.06050'>Skip the Calibration Dance: Targetless Multi-Eye Hand-Eye Calibration from Routine Robot Motion</a></td><td>42</td><td>6</td><td>3D Vision</td><td>다중 카메라 targetless hand-eye 보정의 convex 최적화 방법으로 이론적 보장이 있으나 로봇 학습 주제와 거리가 있음.</td></tr>
<tr><td>179</td><td><a href='https://arxiv.org/abs/2612.06316'>LoopDrive: Compact End-to-End Autonomous Driving with Selectively Looped Transformers</a></td><td>42</td><td>5</td><td>Embodied AI</td><td>end-to-end 주행 모델에 looped Transformer를 선택적으로 적용해 경량화한 연구로 흥미로운 관찰이 있으나 효율 중심 엔지니어링임.</td></tr>
<tr><td>180</td><td><a href='https://arxiv.org/abs/2612.05478'>FSC-PPO: Multi-Agent Reinforcement Learning on ORCA Feasible Velocity Sets for Safe Navigation</a></td><td>42</td><td>5</td><td>RL</td><td>ORCA 실행 가능 속도 집합에서 안전하게 샘플링하는 MARL임. 이론적 근거는 있으나 다중 에이전트 회피 영역에 한정됨.</td></tr>
<tr><td>181</td><td><a href='https://arxiv.org/abs/2612.04816'>Did It Actually Happen? Benchmarking Hallucinations in Instruction-Guided Procedural Video Understanding</a></td><td>42</td><td>4</td><td>Video</td><td>절차 영상에서 실제 수행 여부를 묻는 hallucination benchmark로 egocentric 과제 검증과 일부 연결됨.</td></tr>
<tr><td>182</td><td><a href='https://arxiv.org/abs/2612.05038'>Disentangling 3D Gestalt Completion and Dual-Uncertainty Blind-Spot Reasoning in Autonomous Driving</a></td><td>42</td><td>4</td><td>Multimodal</td><td>driving VLM의 3D 공간 질의 occlusion 추론 benchmark로 평가 자원 성격임.</td></tr>
<tr><td>183</td><td><a href='https://arxiv.org/abs/2612.05574'>SIREN: Semantic Index for REcognition of aNything</a></td><td>42</td><td>4</td><td>3D Vision</td><td>인스턴스 정체성을 보존하는 이산 토큰 semantic 표현으로 semantic world representation과 연결됨</td></tr>
<tr><td>184</td><td><a href='https://arxiv.org/abs/2612.05486'>RNDP-MAE: Multi-scale Contrastive 3D Representation Learning from Point Clouds and RGB-D Images with Masked Autoencoders</a></td><td>42</td><td>3</td><td>3D Vision</td><td>point cloud와 RGB-D를 함께 쓰는 3D MAE 표현 학습으로 incremental함.</td></tr>
<tr><td>185</td><td><a href='https://arxiv.org/abs/2612.05501'>RadGB: Joint Radar-RGB Driving Video Generation, Rain or Shine</a></td><td>42</td><td>3</td><td>Generative</td><td>radar와 RGB 동시 driving 영상 생성으로 simulator 용도임.</td></tr>
<tr><td>186</td><td><a href='https://arxiv.org/abs/2612.05541'>EGSplat: Multiview Evidence-Guided Optimization for Sparse-View 3D Gaussian Splatting</a></td><td>42</td><td>3</td><td>3D Vision</td><td>sparse-view 3DGS 최적화에 multiview evidence를 쓰는 incremental 개선임.</td></tr>
<tr><td>187</td><td><a href='https://arxiv.org/abs/2612.05647'>Seg-RSI: Harness-Tool Co-Evolution for Reasoning Segmentation</a></td><td>42</td><td>3</td><td>Multimodal</td><td>reasoning segmentation agent의 harness와 tool을 함께 진화시키는 failure 대응 접근으로 아이디어는 흥미로움.</td></tr>
<tr><td>188</td><td><a href='https://arxiv.org/abs/2612.05727'>A2O: Asset-to-Occupancy for Vision-Only Semantic 3D Occupancy Auto-Labeling</a></td><td>42</td><td>3</td><td>3D Vision</td><td>image-to-3D asset을 정렬하는 자율주행 occupancy 자동 라벨링으로 mIoU 개선은 있으나 로봇 직접 관련 약함.</td></tr>
<tr><td>189</td><td><a href='https://arxiv.org/abs/2612.04531'>ShatterNet: Progress-Dependent Parameter Sharing for Multi-Agent Reinforcement Learning</a></td><td>42</td><td>3</td><td>RL</td><td>MARL에서 progress에 따라 parameter sharing을 점진 분리하는 단순 아이디어이며 MaMuJoCo 시뮬레이션 한정임.</td></tr>
<tr><td>190</td><td><a href='https://arxiv.org/abs/2612.05322'>Look Again, Then Trust: Question-Conditioned Zooming for Low-Resolution VLM Inference</a></td><td>42</td><td>3</td><td>Multimodal</td><td>질문 조건 zooming의 안정성이 정답 신뢰도를 예측한다는 분석으로 efficient inference 면에서 의미 있으나 로봇 직접 관련 약함.</td></tr>
<tr><td>191</td><td><a href='https://arxiv.org/abs/2612.06006'>Laplacian Flows for Policy Learning</a></td><td>42</td><td>3</td><td>RL</td><td>과거 policy들의 Wasserstein 기하로 정책 업데이트를 정규화하는 RL 방법이며 Atari·MuJoCo 평가에 개선 폭이 작고 로봇 실험은 없음.</td></tr>
<tr><td>192</td><td><a href='https://arxiv.org/abs/2612.04855'>BLIP-3D: Fully Open Recipe and Data for Unified Text-to-3D and Image-to-3D Generation</a></td><td>42</td><td>2</td><td>3D Vision</td><td>open recipe 3D 생성 모델로 engineering과 scale 위주임.</td></tr>
<tr><td>193</td><td><a href='https://arxiv.org/abs/2612.04927'>Geometry-Aware Neural Rendering for High-Resolution Novel View Synthesis</a></td><td>42</td><td>2</td><td>3D Vision</td><td>고해상도 feed-forward 3DGS 렌더링 refiner로 incremental함.</td></tr>
<tr><td>194</td><td><a href='https://arxiv.org/abs/2612.05037'>CoLE: Coordinated Learning and Evolution of Acceleration Policies for Video Diffusion</a></td><td>42</td><td>2</td><td>Video</td><td>video diffusion 가속 정책을 학습해 효율 개선하나 engineering 성격임.</td></tr>
<tr><td>195</td><td><a href='https://arxiv.org/abs/2612.05810'>Probabilistic Transformers for Generative Models</a></td><td>42</td><td>2</td><td>CV</td><td>Transformer token 불확실성을 학습 없이 전파하는 아이디어는 흥미로우나 생성 refinement 응용에 그치고 로봇 연결 약함.</td></tr>
<tr><td>196</td><td><a href='https://arxiv.org/abs/2612.05770'>Chance-Constrained Flow Optimization</a></td><td>42</td><td>2</td><td>LG</td><td>확률 제약을 둔 flow 모델 steering이라는 새 formulation이나 robotics 직접 연결 약함</td></tr>
<tr><td>197</td><td><a href='https://arxiv.org/abs/2612.05897'>Counterfactual First-Success Injection for Text-to-Image Diffusion RL</a></td><td>42</td><td>1</td><td>RL</td><td>T2I diffusion RL에서 counterfactual negative prompt로 첫 성공 샘플을 주입하는 아이디어는 재미있으나 이미지 생성 한정이고 개선 폭도 작음.</td></tr>
<tr><td>198</td><td><a href='https://arxiv.org/abs/2612.04597'>An Integrated Framework for Robotic Assembly Sequence Discovery with Gripper-Aware Feasibility and Force-Guided Execution</a></td><td>40</td><td>7</td><td>Manipulation</td><td>조립 순서 탐색과 force servoing 통합 프레임워크이며 시스템 엔지니어링 성격이 강함.</td></tr>
<tr><td>199</td><td><a href='https://arxiv.org/abs/2612.04953'>System-Level Pipeline Architectures for Eliminating Inference and Data Redundancy in Autonomous Robots</a></td><td>40</td><td>7</td><td>VLA</td><td>VLA 추론 중복 제거(scheduling, reuse, execution)를 정리한 survey이며 새 방법은 없음.</td></tr>
<tr><td>200</td><td><a href='https://arxiv.org/abs/2612.06111'>StyleWarp: Phase-Aligned Gait Models for Stylized, Velocity-Controllable Robot Locomotion</a></td><td>40</td><td>6</td><td>RL</td><td>희소한 animator gait로 stylized 보행과 속도 제어를 하는 캐릭터 로봇 연구이며 3종 실로봇 시연이 있으나 manipulation 주제와 거리가 있음.</td></tr>
<tr><td>201</td><td><a href='https://arxiv.org/abs/2612.04948'>QUEST: Q-Learning for Uncertainty-Guided Efficient Search Teams</a></td><td>40</td><td>5</td><td>RL</td><td>로봇 팀 탐색을 graph Q-learning으로 푸는 방법이며 시뮬레이션 위주이고 manipulation 주제와 거리가 있음.</td></tr>
<tr><td>202</td><td><a href='https://arxiv.org/abs/2612.05821'>KeyLoc: Keypoints, Not Gaussians, as Landmarks for Visual Relocalization</a></td><td>40</td><td>4</td><td>3D Vision</td><td>Gaussian 대신 keypoint landmark로 relocalization을 개선한 작업으로 빠르고 단순하나 incremental임.</td></tr>
<tr><td>203</td><td><a href='https://arxiv.org/abs/2612.06274'>Clay4D: A Video Dataset of Whole-Body and Hand Interactions with Deforming Clay</a></td><td>40</td><td>4</td><td>3D Vision</td><td>도자기 제작 중 전신·손·점토 변형을 담은 ego-exo 데이터셋으로 변형체 hand-object 연구에 쓸 수 있으나 데이터셋 기여 위주임.</td></tr>
<tr><td>204</td><td><a href='https://arxiv.org/abs/2612.05215'>GaussPilot: Querying Gaussian Futures for End-to-End Autonomous Driving</a></td><td>40</td><td>4</td><td>3D Vision</td><td>Gaussian 기반 미래 예측을 쓴 자율주행 플래닝이며 NAVSIM 벤치 점수 개선 중심임.</td></tr>
<tr><td>205</td><td><a href='https://arxiv.org/abs/2612.05465'>MDGS: Leveraging Temporal Consistency through Motion Dictionary Learning for Dynamic Gaussian Splatting</a></td><td>40</td><td>3</td><td>3D Vision</td><td>driving 동적 Gaussian splatting에 motion dictionary를 도입한 incremental 개선임.</td></tr>
<tr><td>206</td><td><a href='https://arxiv.org/abs/2612.04849'>EWC-IA3: Adapter Geometry Determines Forgetting in Continual Parameter-Efficient Fine-Tuning</a></td><td>40</td><td>3</td><td>LG</td><td>continual PEFT에서 IA3의 Fisher 기하가 망각을 줄임을 분석했으나 분류 벤치마크 중심이며 로봇 직접 연결 약함.</td></tr>
<tr><td>207</td><td><a href='https://arxiv.org/abs/2612.05094'>FoveaFocus: Foveated Width-and-Depth Visual Test-Time Scaling for GUI Grounding</a></td><td>40</td><td>2</td><td>Multimodal</td><td>GUI grounding에 foveated test-time scaling을 적용해 아이디어는 쓸만하나 GUI 특화임.</td></tr>
<tr><td>208</td><td><a href='https://arxiv.org/abs/2612.05599'>Learning Along the Way: Student-State Supervision for Interactive Gigapixel Pathology Image Reasoning</a></td><td>40</td><td>2</td><td>Multimodal</td><td>병리 slide를 탐색하는 interactive agent에 student-state 감독을 쓰는 아이디어는 있으나 의료 특화임.</td></tr>
<tr><td>209</td><td><a href='https://arxiv.org/abs/2612.05855'>PunctumOmni: An Evidence-Centric Audiovisual Question Answering Dataset for Temporally Grounded Omni-MLLMs</a></td><td>40</td><td>2</td><td>Multimodal</td><td>omni-MLLM 시간적 증거 grounding 데이터셋·벤치마크로 데이터 기여 위주이며 로봇 관련 낮음.</td></tr>
<tr><td>210</td><td><a href='https://arxiv.org/abs/2612.06122'>Drift Monitor: Calling a Smarter Model Only When a Cheaper Agent Drifts</a></td><td>40</td><td>2</td><td>NLP</td><td>저가 agent의 drift를 작은 모델 monitor로 감지해 강한 모델을 호출하는 failure detection 구조로 개념은 유사하나 LLM 코딩 agent 대상이고 로봇 무관함.</td></tr>
<tr><td>211</td><td><a href='https://arxiv.org/abs/2612.06298'>DDMD-V: Distilling Uniform Discrete Diffusion Models into a One-Step Video Generator</a></td><td>40</td><td>2</td><td>Video</td><td>이산 diffusion 비디오 생성의 one-step distillation이며 world model 연결은 간접적임.</td></tr>
<tr><td>212</td><td><a href='https://arxiv.org/abs/2612.05065'>EDGAR: Experience- and Graph-Guided Recovery for Agentic Reasoning</a></td><td>40</td><td>2</td><td>NLP</td><td>agent 오류 복구를 experience와 graph로 안내하는 방식으로 recovery 주제와 약하게 연결됨</td></tr>
<tr><td>213</td><td><a href='https://arxiv.org/abs/2612.04517'>When Text Lies, Patches Don&#x27;t: Jacobian Lenses for Object Hallucination Detection in Multimodal LLMs</a></td><td>40</td><td>1</td><td>Multimodal</td><td>Jacobian 기반 object hallucination 검출 분석으로 로봇과 무관함.</td></tr>
<tr><td>214</td><td><a href='https://arxiv.org/abs/2612.04657'>PixelProof: Visual Question Generation through Forward-Inverse Agreement</a></td><td>40</td><td>1</td><td>Multimodal</td><td>forward-inverse 일치로 visual QA 데이터를 생성하는 RLVR용 방법임. 로봇 직접 연결 약함.</td></tr>
<tr><td>215</td><td><a href='https://arxiv.org/abs/2612.04682'>Explanations or Attacks? Beyond Adversarial Edits in Visual Counterfactual Explanations</a></td><td>40</td><td>1</td><td>CV</td><td>visual counterfactual explanation과 adversarial 구분 연구로 분류기 설명 위주임.</td></tr>
<tr><td>216</td><td><a href='https://arxiv.org/abs/2612.06004'>LayersAsFrames: Image Layer Decomposition as Video Generation</a></td><td>40</td><td>1</td><td>Video</td><td>이미지 layer 분해를 I2V 생성으로 재정식화한 깔끔한 아이디어이나 디자인 편집 응용이라 로봇과 무관함.</td></tr>
<tr><td>217</td><td><a href='https://arxiv.org/abs/2612.06138'>RAPID: How to distill models in-domain (fast)</a></td><td>40</td><td>1</td><td>LG</td><td>in-domain 빠른 distillation recipe로 실용적이나 기존 기법 조합 수준이며 로봇 무관함.</td></tr>
<tr><td>218</td><td><a href='https://arxiv.org/abs/2612.06311'>Sphere Encoders for One-Step Text-to-Image Generation</a></td><td>40</td><td>1</td><td>CV</td><td>sphere encoder로 one-step T2I를 학습하는 생성모델 작업이며 로봇 무관함.</td></tr>
<tr><td>219</td><td><a href='https://arxiv.org/abs/2612.05701'>Levels of Embodied Intelligence: A Vision and Roadmap toward Self-Evolving Robots</a></td><td>38</td><td>7</td><td>Embodied AI</td><td>자기 진화 로봇의 수준 체계와 감사 보고를 제안한 roadmap 성격의 position 논문임. 실험적 기여가 없음.</td></tr>
<tr><td>220</td><td><a href='https://arxiv.org/abs/2612.04399'>Can We Regress Periods from Differential Representations?</a></td><td>38</td><td>2</td><td>CV</td><td>미분 표현으로 주기를 직접 회귀하는 아이디어는 참신하나 응용 범위가 좁음.</td></tr>
<tr><td>221</td><td><a href='https://arxiv.org/abs/2612.04983'>PhotonJEPA: Self-Supervised Learning in Low Light with Single-Photon Cameras</a></td><td>38</td><td>2</td><td>CV</td><td>single-photon 카메라 JEPA 표현 학습으로 특수 센서 대상임.</td></tr>
<tr><td>222</td><td><a href='https://arxiv.org/abs/2612.05508'>StreamViT-Prune: Causal Token Reduction Inside Vision Transformers for Efficient Streaming Video-LLMs</a></td><td>38</td><td>2</td><td>Video</td><td>streaming Video-LLM ViT 내부 token pruning 효율화임.</td></tr>
<tr><td>223</td><td><a href='https://arxiv.org/abs/2612.05695'>ML-2DGS: Real-Time 2D Gaussian Image Fitting for Individual Targets via Learned Gradient Dynamics</a></td><td>38</td><td>2</td><td>3D Vision</td><td>2D Gaussian 이미지 피팅을 learned optimizer로 가속한 작업으로 실시간성은 좋으나 로봇 연결 약함.</td></tr>
<tr><td>224</td><td><a href='https://arxiv.org/abs/2612.05740'>Synthetic Corruptions Understate Class-Wise Conformal Failures under Real Shift</a></td><td>38</td><td>2</td><td>CV</td><td>segmentation conformal coverage가 실제 shift에서 깨짐을 보인 분석이며 안전성 관점은 흥미롭지만 로봇 적용은 없음.</td></tr>
<tr><td>225</td><td><a href='https://arxiv.org/abs/2612.05164'>GameStation: Benchmarking Multimodal Agents on Long-Horizon Modern Games</a></td><td>38</td><td>2</td><td>Multimodal</td><td>장기 게임 MLLM agent 벤치마크로 embodied와 약하게 연결됨</td></tr>
<tr><td>226</td><td><a href='https://arxiv.org/abs/2612.04714'>Beyond the Current Prediction: Tracking Decoding Trajectories for Object Hallucination Detection in LVLMs</a></td><td>38</td><td>1</td><td>Multimodal</td><td>decoding trajectory 기반 object hallucination 검출로 incremental함.</td></tr>
<tr><td>227</td><td><a href='https://arxiv.org/abs/2612.05158'>Semantic Token Ordering for Faithful Video Diffusion Acceleration</a></td><td>38</td><td>1</td><td>Video</td><td>video diffusion sparse attention 가속으로 engineering 성격임.</td></tr>
<tr><td>228</td><td><a href='https://arxiv.org/abs/2612.05170'>A Geometric Analysis of Density and Amplitude Coupling in Classifier-Free Guidance</a></td><td>38</td><td>1</td><td>Generative</td><td>CFG의 기하 분석으로 이론적이나 로봇과 거리 있음.</td></tr>
<tr><td>229</td><td><a href='https://arxiv.org/abs/2612.05524'>AnyFlow 2.0: Large-Scale Video Diffusion Distillation with Distributional Trajectory Regression</a></td><td>38</td><td>1</td><td>Video</td><td>video diffusion 증류 개선으로 효율 위주 incremental임.</td></tr>
<tr><td>230</td><td><a href='https://arxiv.org/abs/2612.05807'>Lens-MoRE: Unified Image Generation and Editing with Sparse-to-Dense Post-Training</a></td><td>38</td><td>1</td><td>CV</td><td>T2I 생성·편집 통합 모델과 MoE post-training으로 대규모 엔지니어링 성격이 강하고 로봇과 무관함.</td></tr>
<tr><td>231</td><td><a href='https://arxiv.org/abs/2612.06302'>Self-Reinforcing Creativity in Diffusion Generative Models</a></td><td>38</td><td>1</td><td>LG</td><td>자기 모델 기반 novelty 보상으로 diffusion 창의성을 키우는 fine-tuning이며 로봇 무관함.</td></tr>
<tr><td>232</td><td><a href='https://arxiv.org/abs/2612.05159'>Multivariate Time Series Causal Foundation Model with In-Context Learning</a></td><td>38</td><td>1</td><td>LG</td><td>개입 하의 다변량 시계열을 in-context로 예측하는 causal foundation model로 causal 관점은 있으나 합성 데이터 기반이며 로봇 무관함.</td></tr>
<tr><td>233</td><td><a href='https://arxiv.org/abs/2612.05958'>Tracing Perceptual Transfer in Vision-Language Models via Model Merging</a></td><td>38</td><td>1</td><td>Multimodal</td><td>model merging으로 VLM 시각 perception transfer 위치를 분석한 연구로 representation 이해에 도움 되나 수학 추론 벤치마크 중심이고 로봇 무관함.</td></tr>
<tr><td>234</td><td><a href='https://arxiv.org/abs/2612.05356'>Counterexample-Aware Influence Routing for Budgeted LLM Reasoning</a></td><td>38</td><td>1</td><td>NLP</td><td>claim graph 기반 test-time reasoning 연산 배분은 흥미로우나 LLM 한정임</td></tr>
<tr><td>235</td><td><a href='https://arxiv.org/abs/2612.05569'>See, Plan, Act: Aligning Task Progress and Action Execution in GUI Reinforcement Learning</a></td><td>38</td><td>1</td><td>RL</td><td>초록 전문 확인: GUI RL 단계 credit assignment로 GRPO 대비 5.7~14.3pp 향상이나 GUI 한정임</td></tr>
<tr><td>236</td><td><a href='https://arxiv.org/abs/2612.04854'>CoKIO: Command-Conditioned Kinematic-Inertial Odometry with Visual Fusion for Quadruped Robots</a></td><td>35</td><td>6</td><td>Embodied AI</td><td>명령 조건 kinematic-inertial odometry로 사족보행 위치추정을 개선하는 incremental 기법임.</td></tr>
<tr><td>237</td><td><a href='https://arxiv.org/abs/2612.05857'>Quantity-Aware Planning and Grasping for Efficient Multi-Food Packing</a></td><td>35</td><td>6</td><td>Manipulation</td><td>음식 포장 수량 인식 다중 물체 집기 파이프라인으로 응용 시스템 성격이 강함.</td></tr>
<tr><td>238</td><td><a href='https://arxiv.org/abs/2612.04879'>FERN: Fourier Evidential Regression Network for Robotic Information Gathering</a></td><td>35</td><td>5</td><td>LG</td><td>evidential regression 기반 robotic information gathering이며 응용 범위가 좁음.</td></tr>
<tr><td>239</td><td><a href='https://arxiv.org/abs/2612.04979'>Offline to Online: Real time Speed and Traversability adaptation for Global Costmaps</a></td><td>35</td><td>5</td><td>Navigation</td><td>온라인 GP로 traversability 지도를 보정하는 지상 차량 연구이며 실제 야외 시험은 강점이나 novelty는 제한적임.</td></tr>
<tr><td>240</td><td><a href='https://arxiv.org/abs/2612.06320'>EvEgoIMU: Event-based Egocentric-Inertial 3D Human Motion Capture</a></td><td>35</td><td>3</td><td>CV</td><td>event camera와 IMU를 융합한 egocentric 인체 pose 추정이며 로봇과 거리 있음.</td></tr>
<tr><td>241</td><td><a href='https://arxiv.org/abs/2612.04794'>Observability-Aware Surface-Driven Liver Navigation: Calibrated Per-Target Certificates and Sensing Decisions</a></td><td>35</td><td>2</td><td>CV</td><td>간 수술 navigation의 observability 인증 방법으로 의료 특화임.</td></tr>
<tr><td>242</td><td><a href='https://arxiv.org/abs/2612.05101'>Localized Hebbian Learning Stability of Large-Scale On-line Active Learning Systems</a></td><td>35</td><td>2</td><td>LG</td><td>online learning 안정성 이론으로 로봇과 거리 있음.</td></tr>
<tr><td>243</td><td><a href='https://arxiv.org/abs/2612.05205'>CamAct: From Personal Visual Memories to Actions</a></td><td>35</td><td>2</td><td>Multimodal</td><td>개인 사진 앨범 기반 행동 agent benchmark로 로봇 연결 약함.</td></tr>
<tr><td>244</td><td><a href='https://arxiv.org/abs/2612.05634'>DriveSink: Visual Token Compression with Attention-Sink Compensation for Driving MLLMs</a></td><td>35</td><td>2</td><td>Multimodal</td><td>driving MLLM visual token 압축으로 효율 개선 incremental함.</td></tr>
<tr><td>245</td><td><a href='https://arxiv.org/abs/2612.06105'>DuetCrafter: Agentic Hybrid 3D Modeling with Geometric Tools for High-Fidelity Mesh Generation</a></td><td>35</td><td>2</td><td>3D Vision</td><td>agentic 3D 모델링에 native 3D 생성과 geometry tool을 결합한 파이프라인이며 로봇 관련 낮음.</td></tr>
<tr><td>246</td><td><a href='https://arxiv.org/abs/2612.04662'>Confidence-Driven Incremental Modality Selection for Efficient Inference with Large Multimodal Models</a></td><td>35</td><td>2</td><td>Multimodal</td><td>텍스트로 시작해 필요할 때만 이미지를 추가하는 confidence 기반 modality 선택의 efficient inference이나 단순 분류 한정임.</td></tr>
<tr><td>247</td><td><a href='https://arxiv.org/abs/2612.05179'>Can Representation Diagnostics Guide Further Training?</a></td><td>35</td><td>2</td><td>LG</td><td>representation probe가 추가 학습 결정에 쓸모 있는지 묻는 분석으로 물리 예측·offline control도 다루나 결론이 부정적이고 규모가 작음.</td></tr>
<tr><td>248</td><td><a href='https://arxiv.org/abs/2612.06285'>FireAnt: Efficient on-device agentic phone control</a></td><td>35</td><td>2</td><td>Multimodal</td><td>on-device 폰 제어 agent 효율화로 embodied와 거리 있으며 GUI 한정임</td></tr>
<tr><td>249</td><td><a href='https://arxiv.org/abs/2612.04689'>SCULPT: Selective Consensus Unlearning via Layer-Scaled Pooled Task-Vectors for Trustworthy Vision Transformers</a></td><td>35</td><td>1</td><td>Multimodal</td><td>vision foundation model unlearning 방법으로 incremental함.</td></tr>
<tr><td>250</td><td><a href='https://arxiv.org/abs/2612.04976'>Closed-Loop Velocity Matching for Physics-Guided Shape Optimization in Generative Latent Spaces</a></td><td>35</td><td>1</td><td>Generative</td><td>3D 형상의 물리 성능 최적화로 로봇과 거리 있음.</td></tr>
<tr><td>251</td><td><a href='https://arxiv.org/abs/2612.05140'>Fixed-Point Smoothing for Group-Wise Quantization</a></td><td>35</td><td>1</td><td>LG</td><td>diffusion transformer 양자화 smoothing 개선으로 incremental함.</td></tr>
<tr><td>252</td><td><a href='https://arxiv.org/abs/2612.05142'>Rethinking the Final Update: Recovering Quality in Few-Step Diffusion with Distilled Students</a></td><td>35</td><td>1</td><td>Generative</td><td>few-step diffusion 마지막 update 개선으로 incremental함.</td></tr>
<tr><td>253</td><td><a href='https://arxiv.org/abs/2612.05233'>Compatible Multimodal Continual Learning Across Model Upgrades</a></td><td>35</td><td>1</td><td>Multimodal</td><td>MLLM 모델 교체 시 continual learning 호환성 연구임.</td></tr>
<tr><td>254</td><td><a href='https://arxiv.org/abs/2612.05272'>The Good, the Bad, and the Spurious: Interpreting and Editing Sparse Features in Vision-Language Models for Video Anomaly Detection</a></td><td>35</td><td>1</td><td>Multimodal</td><td>VLM sparse feature 해석과 편집 분석으로 로봇 연결 약함.</td></tr>
<tr><td>255</td><td><a href='https://arxiv.org/abs/2612.05437'>Breaking the Feedback Loop: Counterfactual Dual Reallocation for Multimodal Imbalanced Learning</a></td><td>35</td><td>1</td><td>Multimodal</td><td>multimodal imbalance를 counterfactual로 재배분하나 로봇 연결 약함.</td></tr>
<tr><td>256</td><td><a href='https://arxiv.org/abs/2612.05565'>Spectral Components Require Distinct Coefficients</a></td><td>35</td><td>1</td><td>LG</td><td>model merging 스펙트럼 계수 개선으로 incremental함.</td></tr>
<tr><td>257</td><td><a href='https://arxiv.org/abs/2612.04990'>EvoReasoner: Geometry Guided Expert Specialization for Recursive Reasoning</a></td><td>35</td><td>1</td><td>LG</td><td>recursive reasoning 모델의 실패 영역을 CLS 기하로 라우팅하는 expert cascade이며 퍼즐 과제 한정임.</td></tr>
<tr><td>258</td><td><a href='https://arxiv.org/abs/2612.05195'>DLL: Deep Latent Learning via Layer-Wise Latent Supervision</a></td><td>35</td><td>1</td><td>LG</td><td>layer별 latent supervision으로 자기회귀 학습을 보조하는 방법이며 일반 벤치마크 개선 수준임.</td></tr>
<tr><td>259</td><td><a href='https://arxiv.org/abs/2612.05914'>Beyond Eigenfunctions: Divergence Principal Functions for Representation Learning</a></td><td>35</td><td>1</td><td>LG</td><td>contrastive 표현 학습의 divergence별 기하를 일반화한 이론으로 representation 관점은 있으나 로봇 연결 약함.</td></tr>
<tr><td>260</td><td><a href='https://arxiv.org/abs/2612.04583'>Deeper in the Tropics: Transferable Neural Scheduling on Switched Max-Plus Models</a></td><td>35</td><td>1</td><td>RL</td><td>초록 전문 확인: 탐색 없는 신경 정책이 MPC-1+를 6.0~52.3% 앞서고 50x20 zero-shot 전이를 보이나 스케줄링 도메인임</td></tr>
<tr><td>261</td><td><a href='https://arxiv.org/abs/2612.05351'>PTMO: Enable Neural Network for Elastic Matryoshka Inference at Low-Cost</a></td><td>35</td><td>1</td><td>LG</td><td>학습 없이 Matryoshka 변환하는 efficient inference로 robotics 직접 연결 약함</td></tr>
<tr><td>262</td><td><a href='https://arxiv.org/abs/2612.06002'>RLVR Makes Agents Win More, but Not Necessarily Reason More Reliably</a></td><td>35</td><td>1</td><td>RL</td><td>RLVR agent 추론 신뢰성 분석으로 VLM agent 포함하나 robotics 연결 약함</td></tr>
<tr><td>263</td><td><a href='https://arxiv.org/abs/2612.05489'>Padding Picks a Corner: Understanding and Mitigating the Corner Sink in Hierarchical Vision Transformers</a></td><td>35</td><td>0</td><td>CV</td><td>계층 ViT의 corner sink 분석과 완화로 로봇과 무관함.</td></tr>
<tr><td>264</td><td><a href='https://arxiv.org/abs/2612.05253'>Thoughtful Prediction for Data-Efficient Pretraining</a></td><td>35</td><td>0</td><td>NLP</td><td>reasoning RL을 pretraining에 결합해 데이터 효율을 높이는 LLM 연구이며 로봇 무관함.</td></tr>
<tr><td>265</td><td><a href='https://arxiv.org/abs/2612.04687'>Learning from kinodynamic demonstrations for robotic selective fruit harvesting</a></td><td>32</td><td>7</td><td>Manipulation</td><td>사과 수확 LSTM 모방학습으로 접근이 단순하고 실험은 실험실 수준임.</td></tr>
<tr><td>266</td><td><a href='https://arxiv.org/abs/2612.04761'>Space between Views</a></td><td>32</td><td>2</td><td>3D Vision</td><td>sparse capture용 실측 database로 평가 자원 성격임.</td></tr>
<tr><td>267</td><td><a href='https://arxiv.org/abs/2612.05079'>R$^3$-Seg: Relate, Refine, and Retrospect for Open-Vocabulary Road-Scene Segmentation</a></td><td>32</td><td>2</td><td>CV</td><td>도로 장면 open-vocabulary segmentation으로 incremental함.</td></tr>
<tr><td>268</td><td><a href='https://arxiv.org/abs/2612.05285'>Learning a Unified Policy for Flexible Job-Shop Scheduling With Composable Timing Rules</a></td><td>32</td><td>2</td><td>RL</td><td>job-shop 스케줄링 DRL 정책 통합으로 robotics 거리 있음</td></tr>
<tr><td>269</td><td><a href='https://arxiv.org/abs/2612.05567'>Online Active Testing: Adaptive Importance Sampling for Unbiased Risk Estimation in Data Streams</a></td><td>32</td><td>2</td><td>LG</td><td>스트림 환경 online active testing으로 자율주행 평가 등에 약하게 연결됨</td></tr>
<tr><td>270</td><td><a href='https://arxiv.org/abs/2612.05912'>The Price of Decoupling Recommendation and Exploration in Hybrid Policy Identification</a></td><td>32</td><td>2</td><td>RL</td><td>offline과 online 혼합 policy identification 이론으로 RL 이론이나 robotics 거리 있음</td></tr>
<tr><td>271</td><td><a href='https://arxiv.org/abs/2612.05004'>Fusion-Conditioned Unimodal Learning Improves Multimodal Performance with Missing Modalities</a></td><td>32</td><td>1</td><td>Multimodal</td><td>missing modality 학습 방법으로 incremental함.</td></tr>
<tr><td>272</td><td><a href='https://arxiv.org/abs/2612.05017'>Seeing Objects Is Not Enough: Mitigating Relation Hallucinations in Vision-Language Models</a></td><td>32</td><td>1</td><td>Multimodal</td><td>relation hallucination 완화 방법으로 incremental함.</td></tr>
<tr><td>273</td><td><a href='https://arxiv.org/abs/2612.05649'>ICE: One Input Corrector for Many Frozen Models Across Unseen Domains</a></td><td>32</td><td>1</td><td>CV</td><td>입력 보정기로 unseen domain segmentation robustness를 높이는 incremental 방법임.</td></tr>
<tr><td>274</td><td><a href='https://arxiv.org/abs/2612.05826'>Beyond Similarity: Rethinking Temporal Modeling for AI-Generated Video Detection</a></td><td>32</td><td>1</td><td>Video</td><td>AI 생성 비디오 탐지용 correspondence 구조 모델링이며 로봇과 무관함.</td></tr>
<tr><td>275</td><td><a href='https://arxiv.org/abs/2612.06310'>Divide and Accelerate: Exploiting Source-Target Asymmetry for Efficient Video Editing</a></td><td>32</td><td>1</td><td>Video</td><td>비디오 편집 diffusion의 source/target token 비대칭을 쓴 training-free 가속이며 로봇 무관함.</td></tr>
<tr><td>276</td><td><a href='https://arxiv.org/abs/2612.06314'>ScaleTok: How Should Latent Token Budgets Scale for Diffusion Transformers?</a></td><td>32</td><td>1</td><td>CV</td><td>DiT용 latent token budget scaling 분석이며 로봇 무관함.</td></tr>
<tr><td>277</td><td><a href='https://arxiv.org/abs/2612.05089'>In a New Light: Recursive Goal Branching for Scientific Discovery</a></td><td>32</td><td>1</td><td>NLP</td><td>agent가 탐색 목표 자체를 분기하는 아이디어는 흥미로우나 과학 발견 벤치마크 한정이며 로봇 무관함.</td></tr>
<tr><td>278</td><td><a href='https://arxiv.org/abs/2612.05739'>Beyond the Decision Boundary: Explaining Anomaly Detectors through Counterfactuals</a></td><td>32</td><td>1</td><td>LG</td><td>anomaly detector에 대한 counterfactual 설명 생성이며 tabular 중심이고 로봇 무관함.</td></tr>
<tr><td>279</td><td><a href='https://arxiv.org/abs/2612.06059'>Diffusion Adaptation Under Distribution Shifts via Distributionally Robust Optimization</a></td><td>32</td><td>1</td><td>LG</td><td>diffusion fine-tuning을 group 분포 shift에 robust하게 하는 DRO 방법이며 로봇 무관함.</td></tr>
<tr><td>280</td><td><a href='https://arxiv.org/abs/2612.04779'>Decoder-Predicted Skip Alignment for Multiscale Dynamics with Advection</a></td><td>32</td><td>1</td><td>LG</td><td>난류 dynamics 학습용 U-Net skip 구조 개선으로 incremental임</td></tr>
<tr><td>281</td><td><a href='https://arxiv.org/abs/2612.04958'>CSA: Training-Free Test-Time Adaptation via Correlation Space Transformation</a></td><td>32</td><td>0</td><td>Multimodal</td><td>training-free test-time adaptation 개선으로 로봇과 무관함.</td></tr>
<tr><td>282</td><td><a href='https://arxiv.org/abs/2612.05496'>REPR: Representation Reconstruction for End-to-End Tuning with Latent Diffusion Models</a></td><td>32</td><td>0</td><td>Generative</td><td>latent diffusion 표현 정렬 개선으로 incremental함.</td></tr>
<tr><td>283</td><td><a href='https://arxiv.org/abs/2612.04869'>The Budget Decides the Drafter: Cross-Entropy Rates for Speculative Decoding</a></td><td>32</td><td>0</td><td>NLP</td><td>speculative decoding에서 budget별 drafter 평가 이론으로 효율 추론 분석이나 로봇 무관함.</td></tr>
<tr><td>284</td><td><a href='https://arxiv.org/abs/2612.05193'>PalmEV: Edge AI for Confined-Space Navigation on a Palm-Sized Drone Using Monocular Embedded Event-Based Vision</a></td><td>30</td><td>5</td><td>Navigation</td><td>event 카메라 기반 초소형 드론 navigation 시스템으로 임베디드 구현은 좋으나 학습적 기여는 제한적임.</td></tr>
<tr><td>285</td><td><a href='https://arxiv.org/abs/2612.06219'>DisasterWorld: A Benchmark for Survivor Search in Immediate Post-Disaster Response</a></td><td>30</td><td>5</td><td>Embodied AI</td><td>재난 생존자 탐색 multi-robot benchmark이며 환경 제공이 주된 기여임.</td></tr>
<tr><td>286</td><td><a href='https://arxiv.org/abs/2612.04460'>ConVeRT: Verifying Offline VLM Constraints for Weather-Aware Driving Policy Fine-Tuning</a></td><td>30</td><td>4</td><td>RL</td><td>VLM 제약을 이용한 자율주행 RL fine-tuning이나 효과가 불분명하고 저자도 VLM 기여를 부정함.</td></tr>
<tr><td>287</td><td><a href='https://arxiv.org/abs/2612.06236'>Compensating for Time Delay in Risk-Sensitive Teleoperation</a></td><td>30</td><td>4</td><td>Embodied AI</td><td>지연 보상 teleoperation에 위험 민감 인간 모델을 적용함. 참여자 14명 연구이고 로봇 학습과 거리가 있음.</td></tr>
<tr><td>288</td><td><a href='https://arxiv.org/abs/2612.04930'>ObliqueLoc: Continuous Oblique-View UAV Geo-Localization Using a Georeferenced 2D Map</a></td><td>30</td><td>3</td><td>Navigation</td><td>UAV 지도 기반 geo-localization으로 응용 특화임.</td></tr>
<tr><td>289</td><td><a href='https://arxiv.org/abs/2612.05768'>Z-Twin: From Anatomy Atlas to Physics Simulation of the Human Body - Contracting Soft-Tissue Muscles Produce Functional Movement</a></td><td>30</td><td>3</td><td>RL</td><td>해부학 atlas 기반 FEM 근골격 모델과 RL 보행 policy로 biomech 디지털 트윈 개념 증명이며 로봇 학습과 거리 있음.</td></tr>
<tr><td>290</td><td><a href='https://arxiv.org/abs/2612.05591'>Tuning the Tuner: The Hyper-Hyperparameter Sensitivity of AutoRL</a></td><td>30</td><td>3</td><td>RL</td><td>AutoRL의 hyper-hyperparameter 민감도를 PPO로 실증한 연구로 RL 실무에 참고되나 부정적 결과 위주이며 로봇 직접 관련 약함.</td></tr>
<tr><td>291</td><td><a href='https://arxiv.org/abs/2612.06025'>A Two-Stage LLM-Driven Generalized Framework for Joint Order-Rack Optimization in RMFS</a></td><td>30</td><td>3</td><td>LG</td><td>로봇 물류 창고 주문과 rack 최적화에 LLM을 쓰나 incremental 응용임</td></tr>
<tr><td>292</td><td><a href='https://arxiv.org/abs/2612.04602'>HOD: The Hyperspectral Object Dataset</a></td><td>30</td><td>2</td><td>CV</td><td>hyperspectral multi-view dataset 기여로 로봇 연결 약함.</td></tr>
<tr><td>293</td><td><a href='https://arxiv.org/abs/2612.05439'>AirViewCars: Aerial Views for Active Fine-Grained Vehicle Recognition</a></td><td>30</td><td>2</td><td>CV</td><td>항공 시점 차량 세부 인식 dataset임.</td></tr>
<tr><td>294</td><td><a href='https://arxiv.org/abs/2612.04458'>Causally aware reinforcement learning agents for autonomous cyber defence</a></td><td>30</td><td>2</td><td>RL</td><td>사이버 방어 환경에서 causal reward 모델과 PPO를 결합한 RL로 로봇과 거리 있음.</td></tr>
<tr><td>295</td><td><a href='https://arxiv.org/abs/2612.05802'>Beyond Joint Angles: Exploring Structured Kinematic Representations for LLM-Based Motion Understanding</a></td><td>30</td><td>2</td><td>Multimodal</td><td>LLM용 인체 운동 kinematic 텍스트 표현 탐구로 로봇과 약하게 연결됨</td></tr>
<tr><td>296</td><td><a href='https://arxiv.org/abs/2612.04507'>WikiVideoQA: Linking Videos to Encyclopedic Knowledge</a></td><td>30</td><td>1</td><td>Video</td><td>비디오 QA용 지식 연결 benchmark로 로봇 관련성 낮음.</td></tr>
<tr><td>297</td><td><a href='https://arxiv.org/abs/2612.05724'>GeXCo: Geometry-Aware World Model Conditioning for Biplanar X-ray-to-CT Reconstruction</a></td><td>30</td><td>1</td><td>CV</td><td>X-ray to CT 재구성에 JEPA world model 조건을 쓴 의료 영상 작업이며 로봇과 무관함.</td></tr>
<tr><td>298</td><td><a href='https://arxiv.org/abs/2612.06022'>CAMP: Selection-Free Test-Time Out-of-Distribution Detection with Vision-Language Models</a></td><td>30</td><td>1</td><td>CV</td><td>VLM 기반 test-time OOD 탐지 점수 개선이며 분류 벤치마크 한정임.</td></tr>
<tr><td>299</td><td><a href='https://arxiv.org/abs/2612.06109'>RSPrune: Removal-Sensitivity-Guided Visual Token Pruning for Ultra-High-Resolution Remote Sensing MLLMs</a></td><td>30</td><td>1</td><td>Multimodal</td><td>원격탐사 MLLM용 training-free visual token pruning으로 효율화 작업이며 로봇 무관함.</td></tr>
<tr><td>300</td><td><a href='https://arxiv.org/abs/2612.06318'>LiteCa: Memory-Efficient Feature Caching for Diffusion Acceleration</a></td><td>30</td><td>1</td><td>CV</td><td>DiT feature caching의 메모리 절감 기법으로 로봇 무관함.</td></tr>
<tr><td>301</td><td><a href='https://arxiv.org/abs/2612.05757'>CARAT: Contrast-Aware Token-Normalized Rollout Allocation for Efficient Group-Relative Policy Optimization</a></td><td>30</td><td>1</td><td>RL</td><td>GRPO rollout 할당 최적화로 LLM RLVR 효율을 높이는 연구이며 로봇 무관함.</td></tr>
<tr><td>302</td><td><a href='https://arxiv.org/abs/2612.05828'>Flow Neural Processes: Efficient Probabilistic Inference via Amortized Probability Flows</a></td><td>30</td><td>1</td><td>LG</td><td>flow matching 기반 Neural Process와 step amortization이며 로봇 무관함.</td></tr>
<tr><td>303</td><td><a href='https://arxiv.org/abs/2612.04824'>Causal Claim-to-Trust Graph: Calibrating Long-Horizon Trust from Claim-Level Failure Provenance</a></td><td>30</td><td>1</td><td>NLP</td><td>claim 단위 실패 원인 추적 신뢰 그래프로 failure diagnosis와 약하게 연결됨</td></tr>
<tr><td>304</td><td><a href='https://arxiv.org/abs/2612.05121'>MMSearchArt: Training Unified Multimodal Deep Research Agents with Scalable Synthetic Task Mixtures</a></td><td>30</td><td>1</td><td>Multimodal</td><td>멀티모달 deep research agent 학습 데이터 혼합으로 robotics 연결 약함</td></tr>
<tr><td>305</td><td><a href='https://arxiv.org/abs/2612.05197'>CoPlan: Interactive Floorplan Co-Design with Structured Spatial Reasoning and Adaptive Memory</a></td><td>30</td><td>1</td><td>Multimodal</td><td>평면도 co-design 공간 추론과 memory 응용이나 robotics 연결 약함</td></tr>
<tr><td>306</td><td><a href='https://arxiv.org/abs/2612.05497'>VeilGRPO: Observation-Masked GRPO for Robust Multi-Turn LLM Agents</a></td><td>30</td><td>1</td><td>RL</td><td>관측 마스킹 GRPO로 multi-turn agent 강건화이며 LLM 한정임</td></tr>
<tr><td>307</td><td><a href='https://arxiv.org/abs/2612.05939'>ESTA-Mem: Compiling Multi-Agent Trajectories into Auditable Memory for High-Resolution Visual Reasoning</a></td><td>30</td><td>1</td><td>Multimodal</td><td>고해상도 시각 추론 agent 궤적 memory로 robotics 연결 약함</td></tr>
<tr><td>308</td><td><a href='https://arxiv.org/abs/2612.04957'>FIRE: Fisher-Inspired Representation Enhancement for Vision-Language Model Adaptation</a></td><td>30</td><td>0</td><td>Multimodal</td><td>CLIP adaptation 최적화 개선으로 incremental함.</td></tr>
<tr><td>309</td><td><a href='https://arxiv.org/abs/2612.05068'>When Unknowns Share the Domain: Semantic Exit Competition for CLIP-Based Open-Set Test-Time Adaptation</a></td><td>30</td><td>0</td><td>Multimodal</td><td>CLIP open-set TTA 방법으로 incremental함.</td></tr>
<tr><td>310</td><td><a href='https://arxiv.org/abs/2612.05488'>Similar yet Better Apart: Learning Routable and Specialized CLIP Experts for General Continual Learning</a></td><td>30</td><td>0</td><td>Multimodal</td><td>CLIP 일반 continual learning expert 구조임.</td></tr>
<tr><td>311</td><td><a href='https://arxiv.org/abs/2612.05589'>CaliPath: Causally Calibrated Shared and Routed Pathways for Continual Learning</a></td><td>30</td><td>0</td><td>CV</td><td>continual recognition 구조 개선임.</td></tr>
<tr><td>312</td><td><a href='https://arxiv.org/abs/2612.04560'>What Standard Evaluation Misses in Small-Model RLVR: Evidence from 30 Countdown Training Runs</a></td><td>30</td><td>0</td><td>NLP</td><td>소형 모델 RLVR의 평가 맹점을 30회 실행으로 분석한 NLP 연구로 로봇 무관함.</td></tr>
<tr><td>313</td><td><a href='https://arxiv.org/abs/2612.04880'>The Edge of Stability Modifies Non-Euclidean Mirror Descent Geometries</a></td><td>30</td><td>0</td><td>LG</td><td>mirror descent의 edge of stability 분석이며 최적화 이론으로 로봇 무관함.</td></tr>
<tr><td>314</td><td><a href='https://arxiv.org/abs/2612.05048'>Native Draft Architectures for Speculative Decoding in the Coding Era</a></td><td>30</td><td>0</td><td>NLP</td><td>코드용 speculative decoding draft 구조이며 로봇 무관함.</td></tr>
<tr><td>315</td><td><a href='https://arxiv.org/abs/2612.05870'>The Erasure Index: Your Model Still Remembers What It Unlearned</a></td><td>30</td><td>0</td><td>NLP</td><td>unlearning 평가 지표 제안으로 robotics와 무관하며 LLM 한정 분석임</td></tr>
<tr><td>316</td><td><a href='https://arxiv.org/abs/2612.06114'>Emergent Symbols or Reasoning Shortcuts?</a></td><td>30</td><td>0</td><td>NLP</td><td>LLM emergent symbol 해석 분석으로 robotics 무관함</td></tr>
<tr><td>317</td><td><a href='https://arxiv.org/abs/2612.05306'>Frozen Task Modules as Router Views for Rehearsal-Free Class-Incremental Learning</a></td><td>30</td><td>0</td><td>CV</td><td>class-incremental learning 라우팅 개선으로 incremental임</td></tr>
<tr><td>318</td><td><a href='https://arxiv.org/abs/2612.05378'>A Map-Aware Hybrid Backtracking Strategy for Random-Tree-Based Robotic Exploration</a></td><td>28</td><td>5</td><td>Navigation</td><td>SRT 탐색의 backtracking 개선이며 전통적 탐색 알고리즘의 incremental 개선임.</td></tr>
<tr><td>319</td><td><a href='https://arxiv.org/abs/2612.05364'>Revisiting Mechanical Hypotheses with Deformable RGB-D Maps</a></td><td>28</td><td>4</td><td>3D Vision</td><td>변형체 RGB-D 지도에서 역학 가설을 재검토하는 방법으로 로봇 학습과 연결이 약하고 시뮬레이션 중심임.</td></tr>
<tr><td>320</td><td><a href='https://arxiv.org/abs/2612.05100'>From Intervention to Skill: Evolving Small--large Language Model Collaboration</a></td><td>28</td><td>2</td><td>NLP</td><td>소형과 대형 LM 협업 개입을 재사용 skill로 바꾸는 방식이며 ALFWorld 등 agent 환경만 다루고 로봇 연결은 약함.</td></tr>
<tr><td>321</td><td><a href='https://arxiv.org/abs/2612.04681'>Remembering Faces for Long-Range Human Tracking</a></td><td>28</td><td>1</td><td>CV</td><td>얼굴 기억 기반 long-range 사람 tracking으로 응용 특화임.</td></tr>
<tr><td>322</td><td><a href='https://arxiv.org/abs/2612.04780'>Models, but Not Humans, Show a Hand Bias in Gaze Target Estimation</a></td><td>28</td><td>1</td><td>CV</td><td>gaze target 모델의 hand bias 분석으로 로봇과 무관함.</td></tr>
<tr><td>323</td><td><a href='https://arxiv.org/abs/2612.05020'>RCPT: Towards Reliable Confidence Post-Training in Object Detection</a></td><td>28</td><td>1</td><td>CV</td><td>detection confidence 보정으로 incremental함.</td></tr>
<tr><td>324</td><td><a href='https://arxiv.org/abs/2612.05651'>Biomedical Self-Supervised Learning using Sequential and Action-Conditioned Prediction: A Proof of Concept in Histopathology</a></td><td>28</td><td>1</td><td>CV</td><td>조직병리 이미지용 seq-JEPA 변형 proof of concept이며 로봇과 무관하고 성능도 SimCLR에 못 미침.</td></tr>
<tr><td>325</td><td><a href='https://arxiv.org/abs/2612.05684'>Punctum: Selective Token Extraction and Evidence Adaptation for AI-Generated Video Detection</a></td><td>28</td><td>1</td><td>Video</td><td>AI 생성 비디오 탐지용 token 선택 모듈이며 로봇과 거리 멈.</td></tr>
<tr><td>326</td><td><a href='https://arxiv.org/abs/2612.06292'>RulerEdit: Quantitative Image Editing via 3D Rulers</a></td><td>28</td><td>1</td><td>CV</td><td>3D 길이를 지정하는 정량적 이미지 편집이며 로봇 무관함.</td></tr>
<tr><td>327</td><td><a href='https://arxiv.org/abs/2612.04752'>Rationality-Agnostic Reinforcement Learning for Quantal Stackelberg Equilibrium: Minimax Regret and Adaptation</a></td><td>28</td><td>1</td><td>RL</td><td>Stackelberg 게임 RL regret 이론이며 로봇 직접 관련 없음.</td></tr>
<tr><td>328</td><td><a href='https://arxiv.org/abs/2612.05374'>SemCDCL: Conflict-Driven Semantic Backjumping for Efficient Language Model Reasoning</a></td><td>28</td><td>1</td><td>NLP</td><td>verifier 실패를 nogood으로 학습하는 test-time 추론 탐색이나 LLM 추론 벤치 한정이고 로봇 연결은 약함.</td></tr>
<tr><td>329</td><td><a href='https://arxiv.org/abs/2612.04571'>TURF: Outcome-Grounded Uncertainty Quantification for Tool-Interacting LLM Agents</a></td><td>28</td><td>1</td><td>NLP</td><td>tool agent 실패 위험 순위 UQ로 failure 주제와 약하게 닿음</td></tr>
<tr><td>330</td><td><a href='https://arxiv.org/abs/2612.04866'>When Small Tool-Using Agents Flag a Corrupted Result Yet Act On It:A Knowledge--Action Gap on Tabular and SQL Tools</a></td><td>28</td><td>1</td><td>NLP</td><td>도구 결과 오염을 알면서 사용하는 gap 분석으로 failure 주제와 약하게 닿음</td></tr>
<tr><td>331</td><td><a href='https://arxiv.org/abs/2612.05227'>PandaProbe: Agents That Learn from Mistakes by Revising Their Own Rules</a></td><td>28</td><td>1</td><td>NLP</td><td>agent 실패로부터 규칙 수정 플랫폼으로 failure learning과 약하게 닿음</td></tr>
<tr><td>332</td><td><a href='https://arxiv.org/abs/2612.05029'>Conserving Relevance in Explaining Transformers with Layer-Wise Relevance Propagation</a></td><td>28</td><td>0</td><td>CV</td><td>LRP 설명 방법 이론 개선으로 로봇과 무관함.</td></tr>
<tr><td>333</td><td><a href='https://arxiv.org/abs/2612.05042'>Objects Have Consequences: Effect-Aware Image Layered Decomposition for Object Removal and Insertion</a></td><td>28</td><td>0</td><td>Generative</td><td>layer 분해 기반 이미지 편집으로 로봇과 무관함.</td></tr>
<tr><td>334</td><td><a href='https://arxiv.org/abs/2612.05297'>Text-Infused Attention and Foreground-Aware Modeling for Zero-Shot Temporal Action Detection</a></td><td>28</td><td>0</td><td>Video</td><td>zero-shot temporal action detection으로 incremental함.</td></tr>
<tr><td>335</td><td><a href='https://arxiv.org/abs/2612.04379'>MORS: Metric-ORthogonal Sparse Factorization for Loss-Aware LLM Compression</a></td><td>28</td><td>0</td><td>LG</td><td>LLM 압축용 sparse dictionary factorization이며 로봇 무관함.</td></tr>
<tr><td>336</td><td><a href='https://arxiv.org/abs/2612.04570'>Does Multi-Agent Debate Beat Sampling? Correction, Dependence and Measurement Error</a></td><td>28</td><td>0</td><td>NLP</td><td>multi-agent debate와 sampling 비교 재평가이며 로봇 무관함.</td></tr>
<tr><td>337</td><td><a href='https://arxiv.org/abs/2612.04974'>Fit2Mix: Zero-Shot Time Series Forecasting with 2k Parameters</a></td><td>28</td><td>0</td><td>LG</td><td>2.4K 파라미터 zero-shot 시계열 예측이며 로봇 무관함.</td></tr>
<tr><td>338</td><td><a href='https://arxiv.org/abs/2612.05083'>Turing Equivalence and Characterizing P with Chain of Continuous Thought Softmax Transformers</a></td><td>28</td><td>0</td><td>NLP</td><td>Coconut transformer의 Turing 등가성 이론 증명이며 로봇 무관함.</td></tr>
<tr><td>339</td><td><a href='https://arxiv.org/abs/2612.05505'>Language Model Circuits Use Fewer Neurons at Higher Learning Rates</a></td><td>28</td><td>0</td><td>NLP</td><td>LM circuit 크기가 learning rate에 따라 변한다는 해석 가능성 분석이며 로봇 무관함.</td></tr>
<tr><td>340</td><td><a href='https://arxiv.org/abs/2612.05275'>Continual Concept Erasure and Restoration of Diffusion Models</a></td><td>28</td><td>0</td><td>CV</td><td>diffusion concept 지속 삭제와 복원으로 robotics 무관함</td></tr>
<tr><td>341</td><td><a href='https://arxiv.org/abs/2612.05292'>DistillCast: On-Policy Preference Optimization via Self-Distillation for Precipitation Nowcasting</a></td><td>28</td><td>0</td><td>CV</td><td>강수 nowcasting preference optimization으로 robotics 무관함</td></tr>
<tr><td>342</td><td><a href='https://arxiv.org/abs/2612.05434'>Weights2Fix: Training-free maintenance of infrastructure segmentation networks by an LLM agent that edits their weights</a></td><td>28</td><td>0</td><td>CV</td><td>LLM agent가 분할망 weight를 수정하는 유지보수로 robotics 연결 약함</td></tr>
<tr><td>343</td><td><a href='https://arxiv.org/abs/2612.05668'>Spiked-Wishart Predictive QDA with Empirical-Bayes Prototype Projection for Exemplar-Free Class-Incremental Learning</a></td><td>28</td><td>0</td><td>CV</td><td>exemplar-free CIL analytic 분류기 개선으로 incremental임</td></tr>
<tr><td>344</td><td><a href='https://arxiv.org/abs/2612.06029'>Multi-Hop Attention Graph Sampling for Masked Diffusion LLMs</a></td><td>28</td><td>0</td><td>NLP</td><td>masked diffusion LLM 샘플러 개선으로 robotics 무관함</td></tr>
<tr><td>345</td><td><a href='https://arxiv.org/abs/2612.05417'>SparseCheck: Sublinear Verification and Targeted Repair for Long Language-Model Reasoning Traces</a></td><td>26</td><td>1</td><td>NLP</td><td>긴 추론 trace의 오류 위치를 희소하게 검증하고 수정하는 inference-time 알고리즘이나 LLM 추론에 한정됨.</td></tr>
<tr><td>346</td><td><a href='https://arxiv.org/abs/2612.04796'>Repair2Skill: A Vision-Language-Action Framework for Robotic Furniture Repair</a></td><td>25</td><td>5</td><td>Embodied AI</td><td>가구 수리 계획을 LLM과 시뮬레이션으로 검증했으나 실제 조작이 없어 VLA라 부르기 어려움.</td></tr>
<tr><td>347</td><td><a href='https://arxiv.org/abs/2612.05862'>A Shared Control Architecture for In-Space Satellite Servicing</a></td><td>25</td><td>5</td><td>Manipulation</td><td>위성 서비스용 공유 제어 구조로 학습 요소가 적고 전통적 teleoperation 프레임워크임.</td></tr>
<tr><td>348</td><td><a href='https://arxiv.org/abs/2612.06079'>An Efficient Autonomous Exploration Method based on Frontier and Space Division for Quadrotors</a></td><td>25</td><td>5</td><td>Navigation</td><td>쿼드로터 frontier 탐색의 공간 분할 개선이며 5~15% 개선에 그치는 incremental 연구임.</td></tr>
<tr><td>349</td><td><a href='https://arxiv.org/abs/2612.05098'>Behavior-aware Hybrid Planning and Control Method for Space Robot-Structure Systems with Vibration Suppression</a></td><td>25</td><td>4</td><td>RL</td><td>우주 로봇 구조 시스템의 DRL 계획과 제어 결합이며 수치 시뮬레이션만 있고 범위가 좁음.</td></tr>
<tr><td>350</td><td><a href='https://arxiv.org/abs/2612.05331'>STAR: Sensing Transport Across Regions for Robotic Gas Source Localization</a></td><td>25</td><td>4</td><td>Embodied AI</td><td>가스 누출원 위치 추정 멀티로봇 방법이며 우선 주제와 거리가 있음.</td></tr>
<tr><td>351</td><td><a href='https://arxiv.org/abs/2612.05421'>Iterative Pose Computation from Line Correspondences</a></td><td>25</td><td>3</td><td>3D Vision</td><td>선 대응 기반 고전 pose 추정 방법임.</td></tr>
<tr><td>352</td><td><a href='https://arxiv.org/abs/2612.05393'>UC-SLAM: A Multimodal SLAM Framework Integrating 4-D Millimeter-Wave Radar and LiDAR for Adverse Weather and Complex Road Conditions</a></td><td>25</td><td>3</td><td>3D Vision</td><td>레이더와 LiDAR 융합 SLAM이며 악천후 공학 개선 중심임.</td></tr>
<tr><td>353</td><td><a href='https://arxiv.org/abs/2612.05452'>Photo2Pano: Calibration-Free Cross-Modal Camera Orientation and Field-of-View Estimation by Matching Photographs to Synthetic Panoramas</a></td><td>25</td><td>2</td><td>CV</td><td>사진 카메라 방향 추정 응용임.</td></tr>
<tr><td>354</td><td><a href='https://arxiv.org/abs/2612.04596'>Generalized Residual Closure: A Unified Theory of Continual Learning and Recursive Self-Improvement</a></td><td>25</td><td>2</td><td>LG</td><td>continual learning과 자기개선을 통합한다는 추상적 이론 주장이며 실험 근거가 초록에서 보이지 않음.</td></tr>
<tr><td>355</td><td><a href='https://arxiv.org/abs/2612.04692'>QLOT: Queried Learned Optimization for Face Landmark Tracking</a></td><td>25</td><td>1</td><td>CV</td><td>얼굴 landmark tracking 최적화로 로봇과 무관함.</td></tr>
<tr><td>356</td><td><a href='https://arxiv.org/abs/2612.05190'>Test-Time Backdoor Detection for GUI Agents by Visual Evidence Persistence</a></td><td>25</td><td>1</td><td>Multimodal</td><td>GUI agent backdoor 검출로 보안 주제임.</td></tr>
<tr><td>357</td><td><a href='https://arxiv.org/abs/2612.05254'>SensiTeX: Sensitivity-Guided Recovery of Temperature, Emissivity, and Texture from Thermal Hyperspectral Images</a></td><td>25</td><td>1</td><td>CV</td><td>열화상 온도, emissivity 분해 방법으로 특수 센서 대상임.</td></tr>
<tr><td>358</td><td><a href='https://arxiv.org/abs/2612.05429'>Vidu S3: Real-Time Interaction, Editing, and Code-Driven Gaming</a></td><td>25</td><td>1</td><td>Video</td><td>실시간 영상 생성 모델 제품 보고서 성격임.</td></tr>
<tr><td>359</td><td><a href='https://arxiv.org/abs/2612.05678'>SCULPT: Selective Class Unlearning with Layerwise Projection Transformations</a></td><td>25</td><td>1</td><td>CV</td><td>class unlearning을 layerwise projection으로 다루며 분류 벤치마크 중심이고 로봇 관련성 없음.</td></tr>
<tr><td>360</td><td><a href='https://arxiv.org/abs/2612.05766'>Multi-Camera for Multi-Illuminant White Balance</a></td><td>25</td><td>1</td><td>CV</td><td>멀티카메라 화이트밸런스 transformer로 computational photography 작업이며 로봇과 무관함.</td></tr>
<tr><td>361</td><td><a href='https://arxiv.org/abs/2612.04622'>Lego-Diffusion: Compositional Structure-Preserving Generative Operators for Multiphysics PDEs from Sparse Observations</a></td><td>25</td><td>1</td><td>LG</td><td>PDE 연산자 블록을 diffusion으로 생성하는 과학 계산 작업이며 로봇 무관함.</td></tr>
<tr><td>362</td><td><a href='https://arxiv.org/abs/2612.06276'>Not Every Token Deserves Softmax</a></td><td>25</td><td>1</td><td>LG</td><td>softmax/linear attention 라우팅 아키텍처이며 로보틱스 연결은 약함.</td></tr>
<tr><td>363</td><td><a href='https://arxiv.org/abs/2612.05288'>Perdura: The Model Decides, the Runtime Keeps State</a></td><td>25</td><td>1</td><td>NLP</td><td>agent harness가 task 상태를 유지하는 구조로 agentic policy와 유사한 발상이나 코드 에이전트 평가에 한정됨.</td></tr>
<tr><td>364</td><td><a href='https://arxiv.org/abs/2612.05645'>E2Mem: Learning to Evolve Agentic Memory Efficiently via Reasoning within Semantic Boundaries</a></td><td>25</td><td>1</td><td>NLP</td><td>의미 경계 단위로 agent memory를 RL로 구성하는 LLM agent 연구이며 LongMemEval 한정이라 robot memory와는 거리가 있음.</td></tr>
<tr><td>365</td><td><a href='https://arxiv.org/abs/2612.04639'>Agentic Aerospace Engineering Design Case Study Using GenAI Workbench</a></td><td>25</td><td>1</td><td>NLP</td><td>로켓 설계 LLM agent 사례 연구로 robotics 연결 약함</td></tr>
<tr><td>366</td><td><a href='https://arxiv.org/abs/2612.04626'>Is an AI Agent a Medical Reader? A Controlled Human-Agent Annotation Study for Medical Image Segmentation</a></td><td>25</td><td>0</td><td>CV</td><td>의료 영상 annotation에서 agent 대 사람 비교 연구로 로봇과 무관함.</td></tr>
<tr><td>367</td><td><a href='https://arxiv.org/abs/2612.04654'>LoRAception: Predicting and Composing LoRAs for Content-Preserving Style Transfer</a></td><td>25</td><td>0</td><td>Generative</td><td>style transfer용 LoRA 예측으로 로봇과 무관함.</td></tr>
<tr><td>368</td><td><a href='https://arxiv.org/abs/2612.04671'>Taxonomy-Guided Sparse Autoencoders for Biologically Meaningful Concepts</a></td><td>25</td><td>0</td><td>CV</td><td>생물 분류 기반 SAE로 로봇과 무관함.</td></tr>
<tr><td>369</td><td><a href='https://arxiv.org/abs/2612.04811'>MLLM-Edit: Benchmarking Image Forgery Detection and Localization under MLLM-based Editing</a></td><td>25</td><td>0</td><td>CV</td><td>MLLM 편집 위조 검출 benchmark로 로봇과 무관함.</td></tr>
<tr><td>370</td><td><a href='https://arxiv.org/abs/2612.04851'>MOTSR: Learning Multi-Order Temporal Dynamics with Spatial Residuals for Generalizable AI-Generated Video Detection</a></td><td>25</td><td>0</td><td>Video</td><td>AI 생성 영상 검출로 로봇과 무관함.</td></tr>
<tr><td>371</td><td><a href='https://arxiv.org/abs/2612.04917'>Rule2Referee: An Efficient Referee Framework for Functional Fitness via Rulebook and Video Alignment</a></td><td>25</td><td>0</td><td>Video</td><td>운동 심판용 rulebook 영상 분석으로 응용 특화임.</td></tr>
<tr><td>372</td><td><a href='https://arxiv.org/abs/2612.04770'>SpeedForce: Hardware-Aligned Message Passing for Neural Network Interatomic Potentials</a></td><td>25</td><td>0</td><td>LG</td><td>분자동역학용 interatomic potential의 하드웨어 최적화로 로봇 무관함.</td></tr>
<tr><td>373</td><td><a href='https://arxiv.org/abs/2612.05032'>The Price of Generality in Time Series Foundation Models: GRAIN for Yearly Forecasting</a></td><td>25</td><td>0</td><td>LG</td><td>연간 시계열 specialist prior-data 네트워크이며 로봇 무관함.</td></tr>
<tr><td>374</td><td><a href='https://arxiv.org/abs/2612.05070'>System Prompt Extraction against Vision-Language Models</a></td><td>25</td><td>0</td><td>Multimodal</td><td>VLM 시스템 프롬프트를 이미지로 추출하는 보안 공격이며 로봇 무관함.</td></tr>
<tr><td>375</td><td><a href='https://arxiv.org/abs/2612.05146'>Forecasting Seismic Wavefields with Latent Flow Matching for Earthquake Early Warning</a></td><td>25</td><td>0</td><td>LG</td><td>지진파 forecasting용 latent flow matching으로 로봇 무관함.</td></tr>
<tr><td>376</td><td><a href='https://arxiv.org/abs/2612.05185'>CORE: Counterfactual Robust Expert Learning for Backdoor-Resilient Continual Learning</a></td><td>25</td><td>0</td><td>LG</td><td>backdoor에 강한 continual learning 분류 방법이며 로봇 무관함.</td></tr>
<tr><td>377</td><td><a href='https://arxiv.org/abs/2612.05369'>Move and Reweight: Robust Accuracy under Joint Distribution Shifts Reduces to Margins</a></td><td>25</td><td>0</td><td>LG</td><td>분포 shift 하 robust accuracy의 margin 기반 평가 이론으로 로봇 무관함.</td></tr>
<tr><td>378</td><td><a href='https://arxiv.org/abs/2612.05443'>Source-Free Cross-Domain Continual Learning via Orthogonal Sharpness-Aware Vision Language Models</a></td><td>25</td><td>0</td><td>LG</td><td>VLM 기반 source-free continual learning으로 분류 중심이며 로봇 무관함.</td></tr>
<tr><td>379</td><td><a href='https://arxiv.org/abs/2612.04874'>TMin: Efficiently Post-Training Terminal Agents Enables Studying Reward Hacking with Academic Compute</a></td><td>25</td><td>0</td><td>RL</td><td>terminal agent RL reward hacking 연구 인프라로 robotics 무관함</td></tr>
<tr><td>380</td><td><a href='https://arxiv.org/abs/2612.05200'>SLED-LoRA: Streaming LoRA Expert Discovery for Metadata-Free Continual Adaptation of Large Language Models</a></td><td>25</td><td>0</td><td>NLP</td><td>LLM continual LoRA expert 발견으로 robotics 무관함</td></tr>
<tr><td>381</td><td><a href='https://arxiv.org/abs/2612.05225'>SHARK: A Sequential Head for Agentic Roadmaps over Evolving ToolKits</a></td><td>25</td><td>0</td><td>NLP</td><td>함수 호출 agent planner head로 robotics 무관함</td></tr>
<tr><td>382</td><td><a href='https://arxiv.org/abs/2612.05422'>GAPMem: Boundary-First Graph-Constrained Preference Memory Formation for Personalized LLM Agents</a></td><td>25</td><td>0</td><td>NLP</td><td>개인화 agent 선호 memory로 robotics 무관함</td></tr>
<tr><td>383</td><td><a href='https://arxiv.org/abs/2612.05516'>SpikeRSI: Recursive Self-Improvement for Spiking Neural Network Design</a></td><td>25</td><td>0</td><td>LG</td><td>SNN 설계 recursive self-improvement로 robotics 무관함</td></tr>
<tr><td>384</td><td><a href='https://arxiv.org/abs/2612.05535'>Beyond Character Accuracy: Rewarding Complete Text in Infographic Image Generation</a></td><td>25</td><td>0</td><td>CV</td><td>인포그래픽 텍스트 생성 reward로 robotics 무관함</td></tr>
<tr><td>385</td><td><a href='https://arxiv.org/abs/2612.05659'>Trace-Aligned Diagnostics for Agentic AI Pipelines</a></td><td>25</td><td>0</td><td>NLP</td><td>agent pipeline trace 기반 진단으로 failure diagnosis 관점은 있으나 LLM 한정임</td></tr>
<tr><td>386</td><td><a href='https://arxiv.org/abs/2612.05702'>A Survey for LLM Agent Trajectory Analysis: From Failure Attribution to Enhancement</a></td><td>25</td><td>0</td><td>NLP</td><td>LLM agent 실패 귀인 survey로 robotics 연결 약함</td></tr>
<tr><td>387</td><td><a href='https://arxiv.org/abs/2612.05953'>TraceMetis: Towards Agent Comprehensibility</a></td><td>25</td><td>0</td><td>NLP</td><td>agent 실행 trace 이해 도구로 robotics 무관함</td></tr>
<tr><td>388</td><td><a href='https://arxiv.org/abs/2612.06066'>EVA-Reason: Learning Adaptive Evidence Acquisition for Neuroimaging Reasoning</a></td><td>25</td><td>0</td><td>Multimodal</td><td>신경영상 추론 evidence 획득 학습 의료 응용으로 robotics 무관함</td></tr>
<tr><td>389</td><td><a href='https://arxiv.org/abs/2612.06067'>Scaling Neural Network Verification with Distributed $αβ$-CROWN</a></td><td>25</td><td>0</td><td>LG</td><td>신경망 검증기 분산 확장 엔지니어링으로 robotics 연결 약함</td></tr>
<tr><td>390</td><td><a href='https://arxiv.org/abs/2612.04395'>A Five-Era Taxonomy and Benchmark Framework for Lane Detection: From Classical Heuristics to Vision Foundation Models in Autonomous Driving</a></td><td>22</td><td>1</td><td>CV</td><td>차선 검출 survey로 새 방법 없고 로봇 학습과 거리 있음.</td></tr>
<tr><td>391</td><td><a href='https://arxiv.org/abs/2612.06155'>Preference-guided Pareto enhancement for complementary low-light object detection</a></td><td>22</td><td>1</td><td>CV</td><td>저조도 객체 탐지용 Pareto enhancement로 개선이 dataset 의존적이고 로봇 관련 낮음.</td></tr>
<tr><td>392</td><td><a href='https://arxiv.org/abs/2612.04908'>Deterministic and Probabilistic Spatio-Temporal Interaction Order Prediction from Human Mobility</a></td><td>22</td><td>1</td><td>LG</td><td>인간 이동 데이터의 상호작용 순서 예측 diffusion이며 로봇과 거리 멈.</td></tr>
<tr><td>393</td><td><a href='https://arxiv.org/abs/2612.04967'>Diversity Is Measured, Not Assumed: Generating Memory Evaluations from Real Order Histories</a></td><td>22</td><td>1</td><td>NLP</td><td>소비자 메모리 벤치마크 생성 파이프라인으로 agent memory를 다루나 쇼핑 도메인이며 로봇 무관함.</td></tr>
<tr><td>394</td><td><a href='https://arxiv.org/abs/2612.05359'>UADT: Uplift-Aware Decision Transformer for Budget-Constrained Sequential Marketing Incentive Allocation</a></td><td>22</td><td>1</td><td>RL</td><td>마케팅 인센티브 배분용 uplift-aware Decision Transformer로 로봇 무관함.</td></tr>
<tr><td>395</td><td><a href='https://arxiv.org/abs/2612.05705'>A Measure of Cross-Modal Deviation: Quantifying Adherence to Cross-Modal Patterns in the Comparison of Multimodal Datasets</a></td><td>22</td><td>1</td><td>Multimodal</td><td>CCA 기반 cross-modal 데이터셋 비교 지표로 로봇 직접 관련 약함.</td></tr>
<tr><td>396</td><td><a href='https://arxiv.org/abs/2612.06175'>A Mixed-Integer Optimization Approach for Finite 2D Tiling Problems</a></td><td>22</td><td>1</td><td>LG</td><td>2D 타일링 혼합정수 최적화로 robotics 연결 약함</td></tr>
<tr><td>397</td><td><a href='https://arxiv.org/abs/2612.04568'>SoftFER: Rethinking Facial Expression Recognition from a Human-Inspired Perspective</a></td><td>22</td><td>0</td><td>CV</td><td>표정 인식 label 정의 변경 수준으로 로봇과 무관함.</td></tr>
<tr><td>398</td><td><a href='https://arxiv.org/abs/2612.04956'>OWA-LAD: Open-World Agentic Component Modeling for Training-Free Logical Anomaly Detection</a></td><td>22</td><td>0</td><td>CV</td><td>산업 이상 검출로 로봇과 무관함.</td></tr>
<tr><td>399</td><td><a href='https://arxiv.org/abs/2612.04981'>Task-Oriented Variable-Rate DCVC-RT for Object Detection</a></td><td>22</td><td>0</td><td>Video</td><td>비디오 codec 최적화로 로봇과 무관함.</td></tr>
<tr><td>400</td><td><a href='https://arxiv.org/abs/2612.04991'>SonoMeasure: Beyond Visual Recognition Toward Quantitative Ultrasound Understanding</a></td><td>22</td><td>0</td><td>Multimodal</td><td>초음파 정량 측정 benchmark로 의료 특화임.</td></tr>
<tr><td>401</td><td><a href='https://arxiv.org/abs/2612.05239'>Belay That Token: Free Spatial Priors for Semi-Supervised Hierarchical Multi-Label Classification</a></td><td>22</td><td>0</td><td>CV</td><td>semi-supervised multi-label 분류 개선임.</td></tr>
<tr><td>402</td><td><a href='https://arxiv.org/abs/2612.05262'>HieraJEPA: Hierarchical Joint-Embedding Predictive Architecture for Domain-Adaptive Object Detection</a></td><td>22</td><td>0</td><td>CV</td><td>domain-adaptive detection JEPA로 incremental함.</td></tr>
<tr><td>403</td><td><a href='https://arxiv.org/abs/2612.05432'>AnoPrune: Training-Free Normality-Guided Token Pruning for Industrial Anomaly QA</a></td><td>22</td><td>0</td><td>Multimodal</td><td>산업 이상 QA용 token pruning임.</td></tr>
<tr><td>404</td><td><a href='https://arxiv.org/abs/2612.05712'>Adaptive Feature Selection in CNNs through a Novel Feedback Mechanism</a></td><td>22</td><td>0</td><td>CV</td><td>CNN feedback gating 분류 개선으로 novelty·로봇 관련성 모두 낮음.</td></tr>
<tr><td>405</td><td><a href='https://arxiv.org/abs/2612.05872'>MedDM-Bench: Multimodal Evaluation of Decision Models in Medicine</a></td><td>22</td><td>0</td><td>Multimodal</td><td>의료 decision model 벤치마크이며 로봇 무관함.</td></tr>
<tr><td>406</td><td><a href='https://arxiv.org/abs/2612.05878'>CARE: Clinically Aligned Retrieval Evidence for Consistent Radiology Report Generation</a></td><td>22</td><td>0</td><td>Multimodal</td><td>방사선 보고서 생성용 retrieval 정렬 기법이며 로봇과 무관함.</td></tr>
<tr><td>407</td><td><a href='https://arxiv.org/abs/2612.05922'>Similarity-covariant SimGaussDerResNets for joint generalization over scales and image orientations</a></td><td>22</td><td>0</td><td>CV</td><td>scale·rotation covariant Gaussian derivative 네트워크로 소형 데이터셋 분류 중심이며 로봇 무관함.</td></tr>
<tr><td>408</td><td><a href='https://arxiv.org/abs/2612.06273'>Freedom to Group: Gaussian Object Representations for Volumetric Instance Segmentation</a></td><td>22</td><td>0</td><td>CV</td><td>3D 현미경 핵 instance 분할용 Gaussian 표현이며 로봇 무관함.</td></tr>
<tr><td>409</td><td><a href='https://arxiv.org/abs/2612.06315'>ControlEarth: Controllable Ultra-High-Resolution Image Generation for Earth Observation</a></td><td>22</td><td>0</td><td>CV</td><td>위성 영상 4K 제어 생성이며 로봇 무관함.</td></tr>
<tr><td>410</td><td><a href='https://arxiv.org/abs/2612.04475'>What the Geometry of Good Models Tells Us</a></td><td>22</td><td>0</td><td>LG</td><td>Rashomon set 기하 분석으로 tabular 모델 해석성 이론이며 로봇 무관함.</td></tr>
<tr><td>411</td><td><a href='https://arxiv.org/abs/2612.04609'>The Agent Amendments: Repairing exams for trustworthy evaluation</a></td><td>22</td><td>0</td><td>NLP</td><td>agent 벤치마크 파이프라인의 결함 수정 보고로 로봇 무관함.</td></tr>
<tr><td>412</td><td><a href='https://arxiv.org/abs/2612.04835'>TS-Edit: A Model Editing Framework for Adversarial Defense in Time-Series Foundation Models</a></td><td>22</td><td>0</td><td>LG</td><td>시계열 foundation model의 model editing 방어로 로봇 무관함.</td></tr>
<tr><td>413</td><td><a href='https://arxiv.org/abs/2612.04850'>CHALICE: Hardware-Legal Code and Scale Optimization for FP4 Quantization</a></td><td>22</td><td>0</td><td>LG</td><td>FP4 양자화 최적화이며 로봇 무관함.</td></tr>
<tr><td>414</td><td><a href='https://arxiv.org/abs/2612.04912'>Born-FTT:Quantum-Inspired Density Estimation via Neural Functional Tensor Trains</a></td><td>22</td><td>0</td><td>LG</td><td>quantum-inspired tensor train 밀도 추정으로 로봇 무관함.</td></tr>
<tr><td>415</td><td><a href='https://arxiv.org/abs/2612.05039'>Reconstruction-Based Sobolev Supervision for Time Series Forecasting</a></td><td>22</td><td>0</td><td>LG</td><td>시계열 예측용 Sobolev loss로 로봇 무관함.</td></tr>
<tr><td>416</td><td><a href='https://arxiv.org/abs/2612.05082'>LLMDP-U: Compiling LLM Reasoning into Persistent Time-Series Anomaly Detectors</a></td><td>22</td><td>0</td><td>LG</td><td>LLM이 시계열 이상 탐지 프로그램을 컴파일하는 구조로 로봇 무관함.</td></tr>
<tr><td>417</td><td><a href='https://arxiv.org/abs/2612.05144'>Rank as a memory dial: structure and limits of low-rank echo state networks</a></td><td>22</td><td>0</td><td>LG</td><td>low-rank echo state network 이론 분석으로 로봇 무관함.</td></tr>
<tr><td>418</td><td><a href='https://arxiv.org/abs/2612.05152'>Hyan: State-Adaptive Hidden Perturbations for Efficient Ensemble Weather Forecasting</a></td><td>22</td><td>0</td><td>LG</td><td>앙상블 날씨 예측용 hidden perturbation이며 로봇 무관함.</td></tr>
<tr><td>419</td><td><a href='https://arxiv.org/abs/2612.05231'>When Does Fine-Tuning Overtake Prompting? An Accuracy and Cost Analysis of Small Language Models on Narrow Tasks</a></td><td>22</td><td>0</td><td>NLP</td><td>소형 LM의 fine-tuning 대 prompting 비용 분석으로 로봇 무관함.</td></tr>
<tr><td>420</td><td><a href='https://arxiv.org/abs/2612.05476'>The Price of a Vocabulary: Finite-Sample Laws for Time-Series Tokenization</a></td><td>22</td><td>0</td><td>LG</td><td>시계열 tokenization vocabulary 크기 이론으로 로봇 무관함.</td></tr>
<tr><td>421</td><td><a href='https://arxiv.org/abs/2612.05711'>Remove, Compensate, Fold or Factorize? Benchmarking FFN Neuron Pruning in LLMs</a></td><td>22</td><td>0</td><td>NLP</td><td>LLM FFN neuron pruning 벤치마크로 efficient inference 분석이나 로봇 무관함.</td></tr>
<tr><td>422</td><td><a href='https://arxiv.org/abs/2612.05767'>Enhancing global subseasonal forecasts with the multi-clock generative model Rescene-S2S</a></td><td>22</td><td>0</td><td>LG</td><td>subseasonal 기상 예측 생성모델로 로봇 무관함.</td></tr>
<tr><td>423</td><td><a href='https://arxiv.org/abs/2612.05919'>On the role of Learning Rate in a Mixture-of-Experts ResNets</a></td><td>22</td><td>0</td><td>LG</td><td>MoE ResNet에서 learning rate의 역할을 분석한 CIFAR 연구로 로봇 무관함.</td></tr>
<tr><td>424</td><td><a href='https://arxiv.org/abs/2612.04814'>DStreamer: Acceptance-Aligned Diffusion Streaming for High-Throughput Serving and Online RLVR</a></td><td>22</td><td>0</td><td>NLP</td><td>speculative decoding과 online RLVR 가속이며 LLM serving 효율 연구라 로보틱스와 무관함.</td></tr>
<tr><td>425</td><td><a href='https://arxiv.org/abs/2612.04920'>Shifted in Training, Recovered at Inference: Recentering Thinking Models in Privileged On-Policy Self-Distillation</a></td><td>22</td><td>0</td><td>NLP</td><td>self-distillation 학습 후 activation offset을 제거하는 recentering 기법이며 로보틱스와 무관함.</td></tr>
<tr><td>426</td><td><a href='https://arxiv.org/abs/2612.05890'>How Much of a Weight-Space Edit&#x27;s Gain Does an Inference Configuration Recover? A Preregistered Check on Qwen3.5-0.8B</a></td><td>22</td><td>0</td><td>NLP</td><td>특정 주장 재검증 성격의 작은 모델 평가로 novelty와 relevance 모두 낮음</td></tr>
<tr><td>427</td><td><a href='https://arxiv.org/abs/2612.06243'>Take It with a Grain of Salt: When Watermarking Undermines Uncertainty Quantification for LLMs</a></td><td>22</td><td>0</td><td>NLP</td><td>워터마크가 UQ를 해치는 점을 평가한 분석임, robotics 무관함</td></tr>
<tr><td>428</td><td><a href='https://arxiv.org/abs/2612.04464'>ORGWorld: Benchmarking AI Agents as Collaborative Coworkers in Realistic Company Environments</a></td><td>22</td><td>0</td><td>NLP</td><td>조직 업무 agent 벤치마크로 robotics 무관함</td></tr>
<tr><td>429</td><td><a href='https://arxiv.org/abs/2612.04831'>LongMemOS: Zero-LLM-Write Deterministic Long-Term Memory for Enterprise AI Agents</a></td><td>22</td><td>0</td><td>NLP</td><td>결정론적 agent 장기 메모리 시스템으로 robotics 무관함</td></tr>
<tr><td>430</td><td><a href='https://arxiv.org/abs/2612.04951'>The Economics of LLM-Driven Program Search: What Model, Method, and Budget Achieve</a></td><td>22</td><td>0</td><td>NLP</td><td>LLM program search 비용 비교 평가로 robotics 무관함</td></tr>
<tr><td>431</td><td><a href='https://arxiv.org/abs/2612.05484'>Can LLM Agents Program Model Safety? Exploring Autonomous Safety Control in Weight Space</a></td><td>22</td><td>0</td><td>NLP</td><td>agent의 weight 안전 편집 탐구로 robotics 무관함</td></tr>
<tr><td>432</td><td><a href='https://arxiv.org/abs/2612.05557'>Trading Width for Depth: Exact and Approximate Serialization of Shallow Neural Networks into Deep Narrow Networks, with an Extension to Convolutional Architectures</a></td><td>22</td><td>0</td><td>LG</td><td>얕고 넓은 망을 깊고 좁은 망으로 바꾸는 이론으로 robotics 무관함</td></tr>
<tr><td>433</td><td><a href='https://arxiv.org/abs/2612.06167'>Waiting for Gödel: Do Self-Improving Agents Improve at Improving?</a></td><td>22</td><td>0</td><td>NLP</td><td>recursive self-improvement 측정 연구로 robotics 무관함</td></tr>
<tr><td>434</td><td><a href='https://arxiv.org/abs/2612.06188'>Autonomous navigation of interconnected tethered drones in a partially known environment with obstacles</a></td><td>20</td><td>4</td><td>Navigation</td><td>테더 드론 MPC 계획이며 시뮬레이션 전통 제어 연구임.</td></tr>
<tr><td>435</td><td><a href='https://arxiv.org/abs/2612.04661'>Robustness of RGB-T Pedestrian Detection Under Controlled Visible-Branch Degradation</a></td><td>20</td><td>1</td><td>CV</td><td>RGB-T 보행자 검출 robustness 분석으로 incremental함.</td></tr>
<tr><td>436</td><td><a href='https://arxiv.org/abs/2612.05368'>Don&#x27;t Roll the DiCE: Diffusion Certificates for Error Detection in Single-Shot Fringe Projection Profilometry</a></td><td>20</td><td>1</td><td>CV</td><td>fringe projection 3D 측정 오류 검출로 특수 응용임.</td></tr>
<tr><td>437</td><td><a href='https://arxiv.org/abs/2612.05485'>Gaussian Mixture Models on SE(2): A Method for Sparsifying Position-Orientation Data</a></td><td>20</td><td>1</td><td>CV</td><td>SE(2) 가우시안 혼합 수학적 방법으로 로봇과 거리 있음.</td></tr>
<tr><td>438</td><td><a href='https://arxiv.org/abs/2612.04593'>Scholarly Communication Should Employ World Models to Make Implicit Knowledge Explicit</a></td><td>20</td><td>1</td><td>LG</td><td>과학 소통에 world model을 쓰자는 position이며 로봇 world model과 무관함</td></tr>
<tr><td>439</td><td><a href='https://arxiv.org/abs/2612.04843'>EchoRG: Anatomy-Aware Echo Interpretation and Grounded Report Generation</a></td><td>20</td><td>0</td><td>CV</td><td>심초음파 보고서 생성으로 로봇과 무관함.</td></tr>
<tr><td>440</td><td><a href='https://arxiv.org/abs/2612.05066'>StableVG: Maintaining Language-Target Correspondence for Robust Remote Sensing Visual Grounding</a></td><td>20</td><td>0</td><td>CV</td><td>원격 탐사 visual grounding 응용임.</td></tr>
<tr><td>441</td><td><a href='https://arxiv.org/abs/2612.05171'>Generative Multi-Label Image Classification Using a Fixed-Routing Mixture of Experts</a></td><td>20</td><td>0</td><td>CV</td><td>multi-label 분류 MoE로 incremental함.</td></tr>
<tr><td>442</td><td><a href='https://arxiv.org/abs/2612.05319'>When Visual Adaptation Erodes Text Anchors: Cross-Model Anchor Sharing for Zero-Shot Anomaly Detection</a></td><td>20</td><td>0</td><td>CV</td><td>zero-shot anomaly detection 개선임.</td></tr>
<tr><td>443</td><td><a href='https://arxiv.org/abs/2612.05327'>Cross-Annotation Bootstrapping for Weakly Supervised Oriented Object Detection</a></td><td>20</td><td>0</td><td>CV</td><td>약지도 oriented detection 개선임.</td></tr>
<tr><td>444</td><td><a href='https://arxiv.org/abs/2612.05874'>Cutivis: Multimodal Decision Making for Dermatological Disease Recognition and Diagnostic Support</a></td><td>20</td><td>0</td><td>Multimodal</td><td>피부과 진단용 특화 decision model로 로봇과 무관한 응용 작업임.</td></tr>
<tr><td>445</td><td><a href='https://arxiv.org/abs/2612.05990'>RADIANT: Unpaired 3D MRI Supervision for X-Ray Representation Learning</a></td><td>20</td><td>0</td><td>CV</td><td>비짝 MRI로 X-ray encoder를 사전학습하는 의료 영상 작업이며 로봇 무관함.</td></tr>
<tr><td>446</td><td><a href='https://arxiv.org/abs/2612.06248'>Dr. SAM3: Towards Generalizable Text-Prompted 3D Medical Segmentation</a></td><td>20</td><td>0</td><td>CV</td><td>SAM3를 의료 3D 분할에 적응시키는 학습 recipe이며 로봇 무관함.</td></tr>
<tr><td>447</td><td><a href='https://arxiv.org/abs/2612.04721'>PVBoost: Posterior-Calibrated Variance Boosting for Time-Series Anomaly Detection</a></td><td>20</td><td>0</td><td>LG</td><td>시계열 이상 탐지 score 보정이며 로봇 무관함.</td></tr>
<tr><td>448</td><td><a href='https://arxiv.org/abs/2612.05095'>Can Graph Neural Networks Learn Colorful $k$-Path?</a></td><td>20</td><td>0</td><td>LG</td><td>GNN의 colorful k-path 학습 가능성 이론이며 로봇 무관함.</td></tr>
<tr><td>449</td><td><a href='https://arxiv.org/abs/2612.06303'>What Extra Euler Steps Reveal About Residual Networks: Feature Dynamics in Weight-Tied and Untied Stages</a></td><td>20</td><td>0</td><td>CV</td><td>ResNet의 ODE 해석 분석이며 로보틱스 무관함.</td></tr>
<tr><td>450</td><td><a href='https://arxiv.org/abs/2612.04365'>Lead into Gold: The Surprising Effect of Symbolically Generated Deduction Data on LLMs</a></td><td>20</td><td>0</td><td>NLP</td><td>기호적 deduction 합성 데이터의 LLM 효과 연구이며 로보틱스와 무관함.</td></tr>
<tr><td>451</td><td><a href='https://arxiv.org/abs/2612.04818'>Hybrid-Recast: Converting Qwen3 to a GQA-Mamba2 Hybrid</a></td><td>20</td><td>0</td><td>NLP</td><td>Qwen3를 Mamba2 hybrid로 변환하는 기술 보고이며 무관함.</td></tr>
<tr><td>452</td><td><a href='https://arxiv.org/abs/2612.05460'>Solving One Problem with Another: Linear-Cost Diffusion for Long-Context Language Modeling</a></td><td>20</td><td>0</td><td>NLP</td><td>선형 attention 기반 diffusion 언어모델이며 무관함.</td></tr>
<tr><td>453</td><td><a href='https://arxiv.org/abs/2612.04441'>SKILLTIDE: Managing the Tencent Machine Learning Platform Agent with Evolving Skills</a></td><td>20</td><td>0</td><td>NLP</td><td>기업 ML 플랫폼 agent skill 관리 응용으로 robotics 무관함</td></tr>
<tr><td>454</td><td><a href='https://arxiv.org/abs/2612.04598'>AudioAgentBench: Evaluating Multi-Turn Voice Agents on Real-World Tasks</a></td><td>20</td><td>0</td><td>NLP</td><td>음성 agent 벤치마크로 robotics 무관함</td></tr>
<tr><td>455</td><td><a href='https://arxiv.org/abs/2612.04873'>Qure-VL: Long-Tail Automated Radiology Report Generation</a></td><td>20</td><td>0</td><td>Multimodal</td><td>흉부 방사선 리포트 VLM 응용으로 robotics 무관함</td></tr>
<tr><td>456</td><td><a href='https://arxiv.org/abs/2612.05074'>TraceWitness: Evidence-Grounded Evaluation of Chain-of-Thought Reconstructions</a></td><td>20</td><td>0</td><td>NLP</td><td>CoT 재구성 평가로 robotics 무관함</td></tr>
<tr><td>457</td><td><a href='https://arxiv.org/abs/2612.05143'>COMICA: A System for Collaborative Multimodal Iteration in Computer-Aided Design</a></td><td>20</td><td>0</td><td>Multimodal</td><td>2D CAD 협업 편집 시스템으로 robotics 연결 약함</td></tr>
<tr><td>458</td><td><a href='https://arxiv.org/abs/2612.05286'>KACoBench: Kernel-Algorithm Co-Optimization for Neural Network Inference</a></td><td>20</td><td>0</td><td>LG</td><td>추론 커널 co-optimization 벤치마크로 robotics 무관함</td></tr>
<tr><td>459</td><td><a href='https://arxiv.org/abs/2612.05442'>G2GTS: Role-Aware Multimodal Time-Series Forecasting via Sequential Factual Grounding and Predictive Guidance</a></td><td>20</td><td>0</td><td>LG</td><td>멀티모달 시계열 예측으로 robotics 무관함</td></tr>
<tr><td>460</td><td><a href='https://arxiv.org/abs/2612.06015'>CADAgentBench: Benchmarking LLM Agents on End-to-End Mechanical Engineering Workflows</a></td><td>20</td><td>0</td><td>NLP</td><td>기계 설계 CAD agent 벤치마크로 robotics 연결 약함</td></tr>
<tr><td>461</td><td><a href='https://arxiv.org/abs/2612.04619'>Automated 3D Damage Mapping of Historical Covered Timber Bridges Using Multi-View UAV Imagery</a></td><td>18</td><td>1</td><td>CV</td><td>교량 손상 mapping 응용 논문으로 novelty 낮음.</td></tr>
<tr><td>462</td><td><a href='https://arxiv.org/abs/2612.05041'>MuddleBench: Benchmarking LLM Agents Across Surface Ambiguity and Information Completeness</a></td><td>18</td><td>1</td><td>NLP</td><td>LLM agent의 질문 및 행동 판단 benchmark이며 로봇 연결은 약함.</td></tr>
<tr><td>463</td><td><a href='https://arxiv.org/abs/2612.04698'>BuildScale: Sense, Infer, Propagate - A Multimodal Framework for Large-Scale Building Attribute Mapping</a></td><td>18</td><td>0</td><td>CV</td><td>건물 속성 추정 응용으로 로봇과 무관함.</td></tr>
<tr><td>464</td><td><a href='https://arxiv.org/abs/2612.04845'>Parallax: Streaming Polyp Segmentation via Spatial and Temporal References</a></td><td>18</td><td>0</td><td>CV</td><td>용종 분할 응용으로 로봇과 무관함.</td></tr>
<tr><td>465</td><td><a href='https://arxiv.org/abs/2612.04965'>CAMSR: Content-Aware State Space Model for Lightweight Image Super-Resolution</a></td><td>18</td><td>0</td><td>CV</td><td>경량 super-resolution Mamba 구조 개선임.</td></tr>
<tr><td>466</td><td><a href='https://arxiv.org/abs/2612.05207'>PLSS-UDA: Pseudo-Label Self-Selection for Unsupervised Domain Adaptive Image Deblurring</a></td><td>18</td><td>0</td><td>CV</td><td>deblurring domain adaptation으로 incremental함.</td></tr>
<tr><td>467</td><td><a href='https://arxiv.org/abs/2612.05301'>Multi-Object Vector Sketch Animation via Occlusion Resolution and Motion Planning Choreography</a></td><td>18</td><td>0</td><td>Generative</td><td>vector sketch 애니메이션으로 로봇과 무관함.</td></tr>
<tr><td>468</td><td><a href='https://arxiv.org/abs/2612.05643'>ReferClearly - Enabling Referring Segmentation on Specialized Domains with Expressions from Reinforcement Learning Enhanced VLMs</a></td><td>18</td><td>0</td><td>CV</td><td>특수 도메인 referring segmentation임.</td></tr>
<tr><td>469</td><td><a href='https://arxiv.org/abs/2612.06177'>ExCellRep: Explicit Cellular Representations for Biologically Grounded Molecular Prediction from Histology</a></td><td>18</td><td>0</td><td>CV</td><td>조직 슬라이드에서 분자 biomarker를 예측하는 의료 작업이며 로봇 무관함.</td></tr>
<tr><td>470</td><td><a href='https://arxiv.org/abs/2612.04367'>Scaling fMRI Foundation Models with Native-Space Data from Heterogeneous Public Studies</a></td><td>18</td><td>0</td><td>LG</td><td>fMRI foundation model의 native-space 사전학습으로 로봇 무관함.</td></tr>
<tr><td>471</td><td><a href='https://arxiv.org/abs/2612.04890'>RoBlock: Wide and Deep Scaling of Recommender Systems via Embedding Collapse Mitigation</a></td><td>18</td><td>0</td><td>LG</td><td>추천 시스템 embedding collapse 완화 블록으로 로봇 무관함.</td></tr>
<tr><td>472</td><td><a href='https://arxiv.org/abs/2612.05204'>GraphDDR: Divide-Distill-Route Framework for Large-Scale Graphs</a></td><td>18</td><td>0</td><td>LG</td><td>대규모 그래프용 GNN 학습 프레임워크로 로봇 무관함.</td></tr>
<tr><td>473</td><td><a href='https://arxiv.org/abs/2612.05389'>HGAT: Addressing Node Integration Skewness in Graph Neural Networks Using Hop-Wise Attention</a></td><td>18</td><td>0</td><td>LG</td><td>GNN hop-wise attention 개선으로 로봇 무관함.</td></tr>
<tr><td>474</td><td><a href='https://arxiv.org/abs/2612.05681'>DREP: Diffusion Response and Evolution Profiles for Multivariate Time Series Anomaly Detection</a></td><td>18</td><td>0</td><td>LG</td><td>다변량 시계열 이상 탐지용 diffusion profiling으로 로봇 무관함.</td></tr>
<tr><td>475</td><td><a href='https://arxiv.org/abs/2612.05825'>Fewer Messages or Coarser Messages? An Equal-Bit Comparison Between Recurrent Modules</a></td><td>18</td><td>0</td><td>LG</td><td>recurrent 모듈 간 bit 예산 통신 비교로 로봇 무관함.</td></tr>
<tr><td>476</td><td><a href='https://arxiv.org/abs/2612.06200'>Rescaling shapes the geometry and dynamics of learning in ReLU networks</a></td><td>18</td><td>0</td><td>LG</td><td>ReLU 네트워크 rescaling 대칭의 기하 이론이며 로보틱스와 무관함.</td></tr>
<tr><td>477</td><td><a href='https://arxiv.org/abs/2612.06227'>HeadStart: Verifier-Guided Parallel Drafting for Speculative Decoding</a></td><td>18</td><td>0</td><td>NLP</td><td>speculative decoding 가속 기법이며 로보틱스와 무관함.</td></tr>
<tr><td>478</td><td><a href='https://arxiv.org/abs/2612.04520'>Compiling Deterministic and Continuous Programs into Pretrained Transformer Weights</a></td><td>18</td><td>0</td><td>NLP</td><td>MoE 모델 비활성 expert에 프로그램을 삽입하는 보안 성격 연구이며 무관함.</td></tr>
<tr><td>479</td><td><a href='https://arxiv.org/abs/2612.04683'>Loop Deeper or Branch Wider? Final-Loop Mixtures for Looped Language Models</a></td><td>18</td><td>0</td><td>NLP</td><td>looped LM의 final-loop mixture 구조 연구이며 무관함.</td></tr>
<tr><td>480</td><td><a href='https://arxiv.org/abs/2612.04691'>DataSmith: Synthesizing Multilingual Instruction-Tuning Data with the Help of External Tools</a></td><td>18</td><td>0</td><td>NLP</td><td>도구 활용 다국어 SFT 데이터 합성 방법이며 로보틱스와 무관함.</td></tr>
<tr><td>481</td><td><a href='https://arxiv.org/abs/2612.05252'>CurveK: Throughput-Curve Estimation for Batched Speculative Decoding</a></td><td>18</td><td>0</td><td>NLP</td><td>batched speculative decoding의 draft 길이 선택이며 무관함.</td></tr>
<tr><td>482</td><td><a href='https://arxiv.org/abs/2612.05418'>Breaking the Rubric Ceiling: BiLevel Solution-Rubric Co-Evolution for Non-Verifiable Tasks</a></td><td>18</td><td>0</td><td>NLP</td><td>비검증 과제에서 해와 rubric을 공진화하는 LLM 진화 탐색이며 무관함.</td></tr>
<tr><td>483</td><td><a href='https://arxiv.org/abs/2612.05672'>Beyond the Drafting Boundary: Bi-Grained Self-Speculative Decoding via Verifier-Aligned Draft Subnets</a></td><td>18</td><td>0</td><td>NLP</td><td>self-speculative decoding 서브넷 탐색이며 무관함.</td></tr>
<tr><td>484</td><td><a href='https://arxiv.org/abs/2612.06254'>Rethinking Text Simplification Evaluation as Preference Learning</a></td><td>18</td><td>0</td><td>NLP</td><td>텍스트 단순화 평가 지표 연구로 robotics 무관함</td></tr>
<tr><td>485</td><td><a href='https://arxiv.org/abs/2612.06258'>PLAIDEval: A Prompt-Level Axis-controlled Instruction Dataset for Instruction Following with Uniform Evaluation Verifiers</a></td><td>18</td><td>0</td><td>NLP</td><td>instruction following 벤치마크 통합 데이터셋으로 robotics 무관함</td></tr>
<tr><td>486</td><td><a href='https://arxiv.org/abs/2612.04595'>A Game-Integrated On-Device Gaming Assistant</a></td><td>18</td><td>0</td><td>Multimodal</td><td>게임 내장 on-device 어시스턴트 응용으로 robotics 무관함</td></tr>
<tr><td>487</td><td><a href='https://arxiv.org/abs/2612.04936'>Copanion: Towards a Trustworthy Autonomous Research Agent</a></td><td>18</td><td>0</td><td>NLP</td><td>자율 연구 agent 시스템으로 robotics 무관함</td></tr>
<tr><td>488</td><td><a href='https://arxiv.org/abs/2612.04978'>Agent Memory Scaling Laws for Verified Trainium Kernel Generation</a></td><td>18</td><td>0</td><td>NLP</td><td>커널 생성 agent memory scaling 연구로 robotics 무관함</td></tr>
<tr><td>489</td><td><a href='https://arxiv.org/abs/2612.05657'>HarnessTax: How Much Does the Harness Matter for Coding Agents?</a></td><td>18</td><td>0</td><td>NLP</td><td>coding agent harness 비용 분석으로 robotics 무관함</td></tr>
<tr><td>490</td><td><a href='https://arxiv.org/abs/2612.05687'>Search Pathology Diagnosis for Automated Discovery</a></td><td>18</td><td>0</td><td>NLP</td><td>자동 발견 시스템 search 병리 진단으로 robotics 무관함</td></tr>
<tr><td>491</td><td><a href='https://arxiv.org/abs/2612.06032'>Autonomous Archery with a Humanoid Robot</a></td><td>15</td><td>5</td><td>Embodied AI</td><td>휴머노이드 양궁 시스템 구현 보고이며 학습 요소가 적고 실험 범위가 좁음.</td></tr>
<tr><td>492</td><td><a href='https://arxiv.org/abs/2612.06035'>A Hybrid Vision Framework for Autonomous Driving in the FIRA Urban Challenge</a></td><td>15</td><td>4</td><td>Navigation</td><td>FIRA 대회용 경량 비전 주행 시스템 보고로 novelty가 낮음.</td></tr>
<tr><td>493</td><td><a href='https://arxiv.org/abs/2612.05073'>A Simulation Framework for Evaluating Deep-Sea Nodule Collection Using Digital Asset Decoupling and Robot-Centric Streaming</a></td><td>15</td><td>3</td><td>Embodied AI</td><td>심해 광물 채집 시뮬레이션 프레임워크이며 우선 주제와 무관함.</td></tr>
<tr><td>494</td><td><a href='https://arxiv.org/abs/2612.05400'>A Residual-Stabilized Reduced-Order Newtonian FSI Framework for Underwater Tendon-Driven Continuum Robots</a></td><td>15</td><td>3</td><td>Embodied AI</td><td>수중 continuum robot FSI 모델링이라 학습 및 우선 주제와 무관함.</td></tr>
<tr><td>495</td><td><a href='https://arxiv.org/abs/2612.06272'>Gait Synthesis for Bioinspired Soft Slender Robotic Locomotion</a></td><td>15</td><td>3</td><td>Embodied AI</td><td>연체 soft 로봇 gait 합성 모델링이며 우선 주제와 무관함.</td></tr>
<tr><td>496</td><td><a href='https://arxiv.org/abs/2612.04969'>AgriTATSR: Agricultural Task-Aware Thermal Super-Resolution for Crop Water Stress Assessment</a></td><td>15</td><td>0</td><td>CV</td><td>농업 열화상 super-resolution 응용임.</td></tr>
<tr><td>497</td><td><a href='https://arxiv.org/abs/2612.05000'>EasySwitch: Flexible Reference Switching for Long-Horizon Consistent Streaming Avatars</a></td><td>15</td><td>0</td><td>Video</td><td>streaming avatar 생성으로 로봇과 무관함.</td></tr>
<tr><td>498</td><td><a href='https://arxiv.org/abs/2612.05044'>Pixel2Primitives: Geometry-Aware Reconstruction of Editable Scientific Figures</a></td><td>15</td><td>0</td><td>CV</td><td>과학 figure 편집 가능 재구성임.</td></tr>
<tr><td>499</td><td><a href='https://arxiv.org/abs/2612.05150'>MindPrism: Faithful fMRI-to-Image Reconstruction through Structured Conditioning and Initialization</a></td><td>15</td><td>0</td><td>Generative</td><td>fMRI 이미지 복원으로 로봇과 무관함.</td></tr>
<tr><td>500</td><td><a href='https://arxiv.org/abs/2612.05237'>GMPP: Geometry-Aware Multi-Prototype Prompting for Training-Free Cross-Domain One-Shot Medical Image Segmentation</a></td><td>15</td><td>0</td><td>CV</td><td>의료 분할 one-shot 방법임.</td></tr>
<tr><td>501</td><td><a href='https://arxiv.org/abs/2612.05296'>Deep Newton Unfolding Guided Low-Rank Representation for Subspace Clustering</a></td><td>15</td><td>0</td><td>LG</td><td>subspace clustering unfolding 방법임.</td></tr>
<tr><td>502</td><td><a href='https://arxiv.org/abs/2612.05358'>Hierarchical Text-mapped Visual Outlier Exposure for Open-Set Generative Model Attribution</a></td><td>15</td><td>0</td><td>CV</td><td>생성 모델 출처 귀속 forensic임.</td></tr>
<tr><td>503</td><td><a href='https://arxiv.org/abs/2612.05520'>Efficient Generative Video Compression with Causal Latent Modeling</a></td><td>15</td><td>0</td><td>Video</td><td>생성 영상 압축 효율화임.</td></tr>
<tr><td>504</td><td><a href='https://arxiv.org/abs/2612.05608'>PRProducer: Automated Video Creation with a Human-Like Creative Workflow</a></td><td>15</td><td>0</td><td>Video</td><td>자동 영상 제작 workflow임.</td></tr>
<tr><td>505</td><td><a href='https://arxiv.org/abs/2612.04403'>Harness or Fine-Tuning? Execution-Verified Agents for Qiskit-to-CUDA-Q Porting</a></td><td>15</td><td>0</td><td>NLP</td><td>Qiskit-CUDA-Q 코드 포팅 agent 연구로 로봇 무관함.</td></tr>
<tr><td>506</td><td><a href='https://arxiv.org/abs/2612.04455'>Noise Is Cheap, Truncation Is Not: Retraining-Free Compression and Edge Deployment of a Transformer-to-Gradient-Boosting Emergency Triage Model under a Non-Inferiority Rule</a></td><td>15</td><td>0</td><td>NLP</td><td>응급 triage 모델의 retraining-free 압축 평가로 로봇 무관하고 임상 응용 중심임.</td></tr>
<tr><td>507</td><td><a href='https://arxiv.org/abs/2612.04584'>Transferability of Spatiotemporal coVariance Neural Networks for Multiscale fMRI Analysis</a></td><td>15</td><td>0</td><td>LG</td><td>fMRI용 coVariance 네트워크 transferability 이론으로 로봇 무관함.</td></tr>
<tr><td>508</td><td><a href='https://arxiv.org/abs/2612.04644'>A Simple Weighted Regression for Private Linear Contextual Bandits</a></td><td>15</td><td>0</td><td>LG</td><td>private linear contextual bandit 이론으로 로봇 무관함.</td></tr>
<tr><td>509</td><td><a href='https://arxiv.org/abs/2612.04686'>Papersmith: Agent Tutors and Workspace Orchestration for Researcher-Led Scientific Paper Production</a></td><td>15</td><td>0</td><td>NLP</td><td>논문 작성 agent 워크스페이스 프레임워크로 로봇 무관하고 정성 보고에 그침.</td></tr>
<tr><td>510</td><td><a href='https://arxiv.org/abs/2612.04786'>From Quantity to Quality: Cross-Domain Spatial-Temporal Imputation for Water Quality Data with Missing Values</a></td><td>15</td><td>0</td><td>LG</td><td>수질 데이터 결측 보간 diffusion이며 로봇 무관함.</td></tr>
<tr><td>511</td><td><a href='https://arxiv.org/abs/2612.04972'>Do Large Language Models Chase Trends? Evidence from Look-Ahead-Free Daily Forecasts of the Nasdaq-100</a></td><td>15</td><td>0</td><td>NLP</td><td>LLM의 주가 예측 추세 추종 평가로 로봇 무관함.</td></tr>
<tr><td>512</td><td><a href='https://arxiv.org/abs/2612.05078'>Fast and Interpretable Sequence Classification through Lazy Rule Learning</a></td><td>15</td><td>0</td><td>LG</td><td>해석 가능한 sequence 분류 lazy rule 학습으로 로봇 무관함.</td></tr>
<tr><td>513</td><td><a href='https://arxiv.org/abs/2612.05106'>TRACE: Continual Learning for Pretrained ECG Foundation Models</a></td><td>15</td><td>0</td><td>LG</td><td>ECG foundation model continual learning으로 로봇 무관함.</td></tr>
<tr><td>514</td><td><a href='https://arxiv.org/abs/2612.05134'>GROVE: Rethinking Evaluation of Function-Conditioned Protein Design -- Target Specificity or Reference Overlap?</a></td><td>15</td><td>0</td><td>LG</td><td>단백질 설계 평가 진단 연구로 로봇 무관함.</td></tr>
<tr><td>515</td><td><a href='https://arxiv.org/abs/2612.05235'>MedScope: Structured Clinical Optimization through Preference Estimation</a></td><td>15</td><td>0</td><td>NLP</td><td>의료 응답 선호 최적화 기법으로 로봇 무관함.</td></tr>
<tr><td>516</td><td><a href='https://arxiv.org/abs/2612.05255'>ETHOS-flex: Autoregressive Generation of Irregular, Mixed-Type Clinical Event Sequences</a></td><td>15</td><td>0</td><td>LG</td><td>EHR 이벤트 시퀀스 생성 모델로 로봇 무관함.</td></tr>
<tr><td>517</td><td><a href='https://arxiv.org/abs/2612.05267'>Understanding Gradient Dynamics of Restricted Boltzmann Machines for Variational Inference</a></td><td>15</td><td>0</td><td>LG</td><td>RBM 학습 동역학 이론으로 로봇 무관함.</td></tr>
<tr><td>518</td><td><a href='https://arxiv.org/abs/2612.05316'>Amortized Mesh Adaptation on Surfaces using Graph Neural Diffusion</a></td><td>15</td><td>0</td><td>LG</td><td>표면 mesh 적응 GNN으로 수치해석 작업이며 로봇 무관함.</td></tr>
<tr><td>519</td><td><a href='https://arxiv.org/abs/2612.05628'>FirePFN: Fast In-Context Representation Encoding For Scaling Tabular PFNs</a></td><td>15</td><td>0</td><td>LG</td><td>tabular foundation model의 선형 확장 구조로 로봇 무관함.</td></tr>
<tr><td>520</td><td><a href='https://arxiv.org/abs/2612.05653'>Unimodal, Calibrated, and Order-Aware: A Deep Architecture for Reliable Ordinal Regression</a></td><td>15</td><td>0</td><td>LG</td><td>ordinal regression 구조 개선으로 로봇 무관함.</td></tr>
<tr><td>521</td><td><a href='https://arxiv.org/abs/2612.05696'>SVIPE: Sequentially Verified Prior Elicitation for Guaranteed Knowledge-Driven Bayesian Inference</a></td><td>15</td><td>0</td><td>LG</td><td>LLM 기반 Bayesian prior elicitation 검증 프레임워크로 로봇 무관함.</td></tr>
<tr><td>522</td><td><a href='https://arxiv.org/abs/2612.06026'>A Pareto Front of Control Targets for the Learning Dynamics of Recurrent Neural Networks</a></td><td>15</td><td>0</td><td>LG</td><td>RNN 학습 동역학 제어 이론으로 로봇 무관함.</td></tr>
<tr><td>523</td><td><a href='https://arxiv.org/abs/2612.06206'>What a Full Patch Can Tell Us About a Sparse Transcoder: Native readout responses from local slopes to donor replacement</a></td><td>15</td><td>0</td><td>NLP</td><td>sparse transcoder 해석가능성 분석이며 로보틱스 연결 없음.</td></tr>
<tr><td>524</td><td><a href='https://arxiv.org/abs/2612.04579'>Architectural Limits on Working Memory Make LLMs More Human-Like</a></td><td>15</td><td>0</td><td>NLP</td><td>LLM working memory 제약과 인간 유사성 분석이며 무관함.</td></tr>
<tr><td>525</td><td><a href='https://arxiv.org/abs/2612.04768'>QS-Graph: Query-Shot Augmentation and Graph Hyperlink Expansion for Large-Scale Tool Retrieval</a></td><td>15</td><td>0</td><td>NLP</td><td>LLM 도구 검색 개선 기법이며 로보틱스와 무관함.</td></tr>
<tr><td>526</td><td><a href='https://arxiv.org/abs/2612.05001'>Exploiting Symmetry in Low-Rank Decomposition for LoRA Fusion</a></td><td>15</td><td>0</td><td>LG</td><td>LoRA 융합의 대칭성 정렬 기법이며 로보틱스 직접 연결은 없음.</td></tr>
<tr><td>527</td><td><a href='https://arxiv.org/abs/2612.06321'>Linear? Representation? Hypothesis?</a></td><td>15</td><td>0</td><td>NLP</td><td>linear representation hypothesis 개념 정리로 robotics 무관함</td></tr>
<tr><td>528</td><td><a href='https://arxiv.org/abs/2612.04372'>Knowledge compression and reuse in AI and human contributions to mathematics</a></td><td>15</td><td>0</td><td>NLP</td><td>수학 지식 압축과 재사용 측정으로 robotics 무관함</td></tr>
<tr><td>529</td><td><a href='https://arxiv.org/abs/2612.04470'>TagOut: Safely Restricting Agent Tools Without Over-Refusal or False Promises</a></td><td>15</td><td>0</td><td>NLP</td><td>agent 도구 제한 방어 기법으로 robotics 무관함</td></tr>
<tr><td>530</td><td><a href='https://arxiv.org/abs/2612.04538'>BankGateBench: A Regulation-Grounded Benchmark for Human Escalation in Banking Agents</a></td><td>15</td><td>0</td><td>NLP</td><td>은행 agent escalation 벤치마크로 robotics 무관함</td></tr>
<tr><td>531</td><td><a href='https://arxiv.org/abs/2612.04688'>Paper2Frame: Framework-Conditioned Paper-to-Code Generation with Coding Agents</a></td><td>15</td><td>0</td><td>NLP</td><td>paper-to-code 생성 시스템으로 robotics 무관함</td></tr>
<tr><td>532</td><td><a href='https://arxiv.org/abs/2612.05127'>How to Create a Benchmark: Benchmark Best Practices in the Agentic Era</a></td><td>15</td><td>0</td><td>NLP</td><td>벤치마크 제작 가이드 성격으로 robotics 무관함</td></tr>
<tr><td>533</td><td><a href='https://arxiv.org/abs/2612.05184'>RubricRobustness: Evaluating the Sensitivity of Rubrics-Based Benchmarks to Simple Perturbations</a></td><td>15</td><td>0</td><td>NLP</td><td>rubric 벤치마크 민감도 평가로 robotics 무관함</td></tr>
<tr><td>534</td><td><a href='https://arxiv.org/abs/2612.05277'>Model-Dependent Input Perturbation for Softmax Regression: Per-Query Differential Privacy and Random In-Context Learning</a></td><td>15</td><td>0</td><td>LG</td><td>softmax regression 차분 프라이버시 이론으로 robotics 무관함</td></tr>
<tr><td>535</td><td><a href='https://arxiv.org/abs/2612.05448'>Observable-Aligned Learning: Estimation Under Distributional and Dynamical Constraints</a></td><td>15</td><td>0</td><td>LG</td><td>observable 정렬 추정 이론으로 robotics 무관함</td></tr>
<tr><td>536</td><td><a href='https://arxiv.org/abs/2612.05554'>TurnMaster: A Synthetic Spoken Dialogue Benchmark for Voicebot End-Of-Turn detection</a></td><td>15</td><td>0</td><td>NLP</td><td>음성봇 end-of-turn 합성 데이터셋으로 robotics 무관함</td></tr>
<tr><td>537</td><td><a href='https://arxiv.org/abs/2612.05633'>An Evaluation Framework for Agentic AI in Manufacturing Standard Operation and Maintenance Procedures</a></td><td>15</td><td>0</td><td>NLP</td><td>제조 SOP agent 평가 프레임으로 robotics 연결 약함</td></tr>
<tr><td>538</td><td><a href='https://arxiv.org/abs/2612.05675'>Dream-Folding-Bench: Can Coding Agents Fold Proteins on Their Own?</a></td><td>15</td><td>0</td><td>LG</td><td>coding agent 단백질 접힘 벤치마크로 robotics 무관함</td></tr>
<tr><td>539</td><td><a href='https://arxiv.org/abs/2612.05769'>Agentic AI over Edge-Cloud Networks: Task-Centric Microservice Orchestration under Communication Constraints</a></td><td>15</td><td>0</td><td>LG</td><td>edge-cloud agentic 서비스 orchestration으로 robotics 무관함</td></tr>
<tr><td>540</td><td><a href='https://arxiv.org/abs/2612.05893'>Diagnosing State Validity in Agent-Generated Code</a></td><td>15</td><td>0</td><td>NLP</td><td>agent 작성 코드 상태 유효성 진단으로 robotics 무관함</td></tr>
<tr><td>541</td><td><a href='https://arxiv.org/abs/2612.06157'>MedLean: A Modest Step Toward Reviving Formal Medical Verification as a Safety World Model in the Era of MLLMs</a></td><td>15</td><td>0</td><td>Multimodal</td><td>의료 형식 검증을 safety world model로 부르나 로봇과 무관함</td></tr>
<tr><td>542</td><td><a href='https://arxiv.org/abs/2612.06225'>GLANCE: Global-Local Alignment of Neural and Contextual Embeddings for Brain-Language Sentence Retrieval</a></td><td>15</td><td>0</td><td>Multimodal</td><td>sEEG 뇌-언어 문장 검색 연구로 robotics 무관함</td></tr>
<tr><td>543</td><td><a href='https://arxiv.org/abs/2612.04783'>ChipByChip- Design Study of an Adaptable Automated Sorting System</a></td><td>14</td><td>4</td><td>Embodied AI</td><td>전자폐기물 분류 시스템 컨셉 설계 논문이며 학습적 기여가 약함.</td></tr>
<tr><td>544</td><td><a href='https://arxiv.org/abs/2612.05236'>Risk-Aware Decision-Making in LLM Agents: Evaluating Abstention, Verification, and Evidence Freshness</a></td><td>14</td><td>1</td><td>NLP</td><td>LLM agent의 기권 및 검증 판단 평가이며 통제 범위가 좁고 라벨 검증도 부족함.</td></tr>
<tr><td>545</td><td><a href='https://arxiv.org/abs/2612.05380'>EchoMem: Evaluating Implicit Associations in Long-Term Conversational Assistants</a></td><td>14</td><td>1</td><td>NLP</td><td>대화형 assistant memory 암묵 연상 benchmark이며 robot memory와 거리가 있음.</td></tr>
<tr><td>546</td><td><a href='https://arxiv.org/abs/2612.06183'>Class-Conditional Coverage from Label Proportions: PAC Calibration without Instance Labels</a></td><td>14</td><td>0</td><td>LG</td><td>label proportion 기반 conformal calibration 이론이며 로보틱스 연결 없음.</td></tr>
<tr><td>547</td><td><a href='https://arxiv.org/abs/2612.04587'>US Triage Bench: Models Answer the Question Asked and Miss the One That Matters</a></td><td>14</td><td>0</td><td>NLP</td><td>의료 triage 대화 benchmark이며 로보틱스와 무관함.</td></tr>
<tr><td>548</td><td><a href='https://arxiv.org/abs/2612.04837'>A Token Rendering Perspective on Large Language Model Unlearning</a></td><td>14</td><td>0</td><td>NLP</td><td>LLM unlearning 기법이며 로보틱스와 무관함.</td></tr>
<tr><td>549</td><td><a href='https://arxiv.org/abs/2612.05007'>Semantic irreversibility: how language models learn the arrow of time from syntax to reasoning</a></td><td>14</td><td>0</td><td>NLP</td><td>언어 모델의 시간 방향성 측정 분석이며 무관함.</td></tr>
<tr><td>550</td><td><a href='https://arxiv.org/abs/2612.05203'>DECoR: Boosting Coding LLMs Through Disciplined and Scalable Code Pre-Training Data Comment Rewriting</a></td><td>14</td><td>0</td><td>NLP</td><td>코드 사전학습 데이터 주석 재작성이며 무관함.</td></tr>
<tr><td>551</td><td><a href='https://arxiv.org/abs/2612.05736'>A Scoping Review of State-of-the-Art Industrial Use Cases, Hardware Platforms, and Reproducibility of Quadruped Robots</a></td><td>12</td><td>3</td><td>Embodied AI</td><td>산업용 사족보행 로봇 scoping review이며 학습 기여가 없음.</td></tr>
<tr><td>552</td><td><a href='https://arxiv.org/abs/2612.05085'>WSDD11: A Comprehensive Benchmark Dataset and Baseline for Wheat Disease Recognition</a></td><td>12</td><td>0</td><td>CV</td><td>밀 질병 dataset으로 로봇과 무관함.</td></tr>
<tr><td>553</td><td><a href='https://arxiv.org/abs/2612.05130'>Normative Anatomical Modelling for Fair Glaucoma Diagnosis in Vision-Language Models</a></td><td>12</td><td>0</td><td>Multimodal</td><td>녹내장 진단 VLM 공정성으로 로봇과 무관함.</td></tr>
<tr><td>554</td><td><a href='https://arxiv.org/abs/2612.05183'>Lip Readers Are Good Teachers but Blind Critics: Lip-Reading-Supervised Latent Diffusion for a Photoreal Digital Human</a></td><td>12</td><td>0</td><td>Generative</td><td>립싱크 fine-tuning으로 로봇과 무관함.</td></tr>
<tr><td>555</td><td><a href='https://arxiv.org/abs/2612.05242'>TraceScope: Tracing Failures from Evidence to Decision in Upper-GI Endoscopy</a></td><td>12</td><td>0</td><td>Multimodal</td><td>내시경 의료 benchmark로 로봇과 무관함.</td></tr>
<tr><td>556</td><td><a href='https://arxiv.org/abs/2612.05295'>Non-small cell lung cancer segmentation in computational pathology based on rule-based synthetic training data</a></td><td>12</td><td>0</td><td>CV</td><td>폐암 병리 합성 데이터 응용임.</td></tr>
<tr><td>557</td><td><a href='https://arxiv.org/abs/2612.05330'>Graph2Road: Remote Sensing Image Generation in Overpass Scenes Guided by Road Graphs</a></td><td>12</td><td>0</td><td>CV</td><td>원격 탐사 영상 생성으로 로봇과 무관함.</td></tr>
<tr><td>558</td><td><a href='https://arxiv.org/abs/2612.05394'>CellFluent: Unifying Cell Image Understanding and Generation</a></td><td>12</td><td>0</td><td>Multimodal</td><td>세포 이미지 이해 및 생성임.</td></tr>
<tr><td>559</td><td><a href='https://arxiv.org/abs/2612.05397'>Native Evasion Is Not Removal: Recovery-Aware Evaluation and Pathway-Restricted Regeneration for Latent Watermarks</a></td><td>12</td><td>0</td><td>Generative</td><td>watermark 제거 평가 연구임.</td></tr>
<tr><td>560</td><td><a href='https://arxiv.org/abs/2612.05475'>Leave Traces Wherever It Goes: Localized Watermark Recovery for Image-to-Video Generation</a></td><td>12</td><td>0</td><td>Video</td><td>I2V watermark 복구임.</td></tr>
<tr><td>561</td><td><a href='https://arxiv.org/abs/2612.05511'>ContiStyle3D: Continuous Reference-Guided 3D Stylization with Texture-Color Control</a></td><td>12</td><td>0</td><td>3D Vision</td><td>3D stylization 방법임.</td></tr>
<tr><td>562</td><td><a href='https://arxiv.org/abs/2612.05555'>A Deep Learning Benchmark of Geometric Crack-Width Estimators for Concrete Inspection</a></td><td>12</td><td>0</td><td>CV</td><td>콘크리트 균열 폭 benchmark임.</td></tr>
<tr><td>563</td><td><a href='https://arxiv.org/abs/2612.05590'>Unified Physical-Digital Face Security across Lossy Channels</a></td><td>12</td><td>0</td><td>CV</td><td>얼굴 보안 통합 검출임.</td></tr>
<tr><td>564</td><td><a href='https://arxiv.org/abs/2612.05594'>Video Representation and Temporal Modeling for Shoplifting Detection in Retail Environments</a></td><td>12</td><td>0</td><td>Video</td><td>상점 절도 탐지 응용임.</td></tr>
<tr><td>565</td><td><a href='https://arxiv.org/abs/2612.04756'>Shots Are Not Enough: Mask Coverage and Shot Precision in Adversarial Evaluation of Stochastic Quantum Neural Networks</a></td><td>12</td><td>0</td><td>LG</td><td>양자 신경망 adversarial 평가 연구로 로봇 무관함.</td></tr>
<tr><td>566</td><td><a href='https://arxiv.org/abs/2612.04942'>Efficient Bandit Convex Optimization on the Euclidean Ball via Shared Orthogonal Basis Maintenance</a></td><td>12</td><td>0</td><td>LG</td><td>bandit convex optimization 알고리즘 이론이며 로봇 무관함.</td></tr>
<tr><td>567</td><td><a href='https://arxiv.org/abs/2612.05081'>Symbolic Knowledge Distillation for Auditable Credit Scoring at GXS Bank</a></td><td>12</td><td>0</td><td>LG</td><td>신용평가 symbolic distillation 응용 사례로 로봇 무관함.</td></tr>
<tr><td>568</td><td><a href='https://arxiv.org/abs/2612.05168'>Quantum Best Arm Identification with Limited Round of Adaptivity: Lower Bounds and Algorithms</a></td><td>12</td><td>0</td><td>LG</td><td>양자 best arm identification 이론이며 로봇 무관함.</td></tr>
<tr><td>569</td><td><a href='https://arxiv.org/abs/2612.05357'>Mean-Reverting Neural Controlled Stochastic Differential Equations for Financial Volatility Forecasting</a></td><td>12</td><td>0</td><td>LG</td><td>금융 변동성 예측 neural SDE로 로봇 무관함.</td></tr>
<tr><td>570</td><td><a href='https://arxiv.org/abs/2612.05426'>UnitFL: Low-Latency Heterogeneous Federated Learning across the Edge-Cloud Continuum</a></td><td>12</td><td>0</td><td>LG</td><td>edge-cloud federated learning 스케줄링이며 로봇 무관함.</td></tr>
<tr><td>571</td><td><a href='https://arxiv.org/abs/2612.05500'>Understanding the Role of Dropout in Deep Echo State Networks</a></td><td>12</td><td>0</td><td>LG</td><td>Deep ESN dropout 분석으로 로봇 무관함.</td></tr>
<tr><td>572</td><td><a href='https://arxiv.org/abs/2612.05764'>When Does Separable Structure Pay? Restriction Cost and a Predicted Crossing Size in Noise-Weighted Reconstruction</a></td><td>12</td><td>0</td><td>LG</td><td>검출기 신호 재구성 subspace 이론이며 로봇 무관함.</td></tr>
<tr><td>573</td><td><a href='https://arxiv.org/abs/2612.05954'>HypOC: Hypothetical Output Conditioned Prompting for Ranking-Based Classification</a></td><td>12</td><td>0</td><td>NLP</td><td>LLM 논문 선별 ranking 분류 방법으로 로봇 무관함.</td></tr>
<tr><td>574</td><td><a href='https://arxiv.org/abs/2612.06100'>Nonconvex Singular-Value Shrinkage for Low-Rank Image Denoising: Global Linear Convergence and Oracle Error Bounds</a></td><td>12</td><td>0</td><td>CV</td><td>low-rank 영상 denoising의 수렴 이론으로 로봇 무관함.</td></tr>
<tr><td>575</td><td><a href='https://arxiv.org/abs/2612.04461'>Data Diversity Matters: How Varied Data Mixtures Lead to Robust Pretrained Language Models for Luxembourgish</a></td><td>12</td><td>0</td><td>NLP</td><td>룩셈부르크어 encoder 사전학습 데이터 분석이며 로보틱스와 무관함.</td></tr>
<tr><td>576</td><td><a href='https://arxiv.org/abs/2612.05180'>Placement Matters: Retention-Aware Frequency-Support Windows for Fourier-Domain Parameter-Efficient Fine-Tuning</a></td><td>12</td><td>0</td><td>NLP</td><td>Fourier 기반 PEFT 주파수 배치 효과 연구이며 무관함.</td></tr>
<tr><td>577</td><td><a href='https://arxiv.org/abs/2612.06063'>Multilingual classification across the Alzheimer&#x27;s disease continuum comparing linguistic features with fine-tuned language models</a></td><td>12</td><td>0</td><td>NLP</td><td>알츠하이머 언어 특징 분류 응용 연구로 robotics 무관함</td></tr>
<tr><td>578</td><td><a href='https://arxiv.org/abs/2612.06231'>Path Grammars: Separating Surface Order from Structure in Incremental Syntax</a></td><td>12</td><td>0</td><td>NLP</td><td>증분 구문 문법 이론으로 robotics 무관함</td></tr>
<tr><td>579</td><td><a href='https://arxiv.org/abs/2612.04420'>The Impossibility of Universal Alignment: What Must be Sacrificed?</a></td><td>12</td><td>0</td><td>LG</td><td>alignment 불가능성 논의 position 성격으로 robotics 무관함</td></tr>
<tr><td>580</td><td><a href='https://arxiv.org/abs/2612.04590'>Which Read Supplied That Reply? Auditing Shared and Cached MCP Work</a></td><td>12</td><td>0</td><td>NLP</td><td>MCP 호출 감사 기록 분석으로 robotics 무관함</td></tr>
<tr><td>581</td><td><a href='https://arxiv.org/abs/2612.04775'>PsyCogSim: Creating and Evaluating Psychiatry Interview Transcript Generation using Cognitive Model based Synthetic Patient Simulation</a></td><td>12</td><td>0</td><td>NLP</td><td>정신과 면담 합성 시뮬레이션으로 robotics 무관함</td></tr>
<tr><td>582</td><td><a href='https://arxiv.org/abs/2612.04820'>MARPA: A Multi-Agent Large Language Model Framework Grounding Personalised Physical Activity Recommendations in Temporal Wearable Data</a></td><td>12</td><td>0</td><td>LG</td><td>웨어러블 활동 추천 multi-agent 응용으로 robotics 무관함</td></tr>
<tr><td>583</td><td><a href='https://arxiv.org/abs/2612.04853'>Beyond Artifact Fidelity: Measuring Epistemic Drift in LLM-Assisted Digital Forensics</a></td><td>12</td><td>0</td><td>NLP</td><td>디지털 포렌식 LLM 평가로 robotics 무관함</td></tr>
<tr><td>584</td><td><a href='https://arxiv.org/abs/2612.04943'>GeoProblem Factory: A Visual Interaction System for Solvable and Controllable Geometric Problem Generation by Leveraging Symbolic Deduction Engine</a></td><td>12</td><td>0</td><td>NLP</td><td>기하 문제 생성 교육 시스템으로 robotics 무관함</td></tr>
<tr><td>585</td><td><a href='https://arxiv.org/abs/2612.05155'>Garbage In, Verified Out When the Verifier Is Wrong</a></td><td>12</td><td>0</td><td>NLP</td><td>verifier 오류 사례 회고로 robotics 무관함</td></tr>
<tr><td>586</td><td><a href='https://arxiv.org/abs/2612.05241'>Zero-Shot and Few-Shot Detection of Parkinson&#x27;s Disease from Hand-Drawn Wave and Spiral Patterns Using CLIP</a></td><td>12</td><td>0</td><td>CV</td><td>CLIP 기반 파킨슨 탐지 응용으로 robotics 무관함</td></tr>
<tr><td>587</td><td><a href='https://arxiv.org/abs/2612.05290'>ExAb-OPT: Reducing Exact-Payload Exposure in LLM-Based Optimization through Executable Abstraction</a></td><td>12</td><td>0</td><td>NLP</td><td>최적화 프로그램 LLM 생성 시 정보 노출 감소로 robotics 무관함</td></tr>
<tr><td>588</td><td><a href='https://arxiv.org/abs/2612.05459'>Evaluating Enterprise Agents From the Traces They Leave</a></td><td>12</td><td>0</td><td>NLP</td><td>기업 agent trace 평가 조사로 robotics 무관함</td></tr>
<tr><td>589</td><td><a href='https://arxiv.org/abs/2612.05503'>Benchmarking Deep and Foundation Models for Agricultural Crop Price Forecasting and Market Interventions</a></td><td>12</td><td>0</td><td>LG</td><td>농산물 가격 예측 벤치마크로 robotics 무관함</td></tr>
<tr><td>590</td><td><a href='https://arxiv.org/abs/2612.05529'>Beyond Competence: On the Delegability of Expert Work to AI Agents A Study in Clinical Research</a></td><td>12</td><td>0</td><td>NLP</td><td>임상 연구 업무 위임 가능성 연구로 robotics 무관함</td></tr>
<tr><td>591</td><td><a href='https://arxiv.org/abs/2612.05829'>HyFi-Flow: Dependency-Preserving Latent Generation for Hybrid Financial Data Synthesis</a></td><td>12</td><td>0</td><td>LG</td><td>금융 데이터 합성 생성으로 robotics 무관함</td></tr>
<tr><td>592</td><td><a href='https://arxiv.org/abs/2612.06078'>HealthOpsBench: Administrative Work in Outpatient Neurology</a></td><td>12</td><td>0</td><td>NLP</td><td>신경과 행정 업무 agent 벤치마크로 robotics 무관함</td></tr>
<tr><td>593</td><td><a href='https://arxiv.org/abs/2612.06134'>StageGate-RSI: Stage-Decoupled Attribution and Statistically Gated Recursive Self-Improvement for Agentic Vulnerability Discovery</a></td><td>12</td><td>0</td><td>NLP</td><td>취약점 탐지 agent 자기개선으로 robotics 무관함</td></tr>
<tr><td>594</td><td><a href='https://arxiv.org/abs/2612.05373'>FashionDraft: Resolving Structural Ambiguity in Text-To-Image Fashion Generation</a></td><td>10</td><td>0</td><td>Generative</td><td>패션 text-to-image 생성임.</td></tr>
<tr><td>595</td><td><a href='https://arxiv.org/abs/2612.05552'>Instance-Annotated Pseudo-Neuron Image Synthesis via GAN-Diffusion model for Superior Instance Segmentation</a></td><td>10</td><td>0</td><td>CV</td><td>뉴런 이미지 합성임.</td></tr>
<tr><td>596</td><td><a href='https://arxiv.org/abs/2612.05644'>The Post-Learning Era Has Arrived: Design of Nonlinear Imaging Operators by Mathematical Reasoning at Scale</a></td><td>10</td><td>0</td><td>CV</td><td>수학적 reasoning 관점 imaging 에세이임.</td></tr>
<tr><td>597</td><td><a href='https://arxiv.org/abs/2612.05014'>Financial Versus Industry Comparables: Evidence from Deep Learning and AI</a></td><td>10</td><td>0</td><td>LG</td><td>기업 가치평가 comparable 선정 모델로 로봇 무관함.</td></tr>
<tr><td>598</td><td><a href='https://arxiv.org/abs/2612.05361'>GPCRproc: Predicting ligand-dependent activation transition-state structures of G-Protein-Coupled-Receptors</a></td><td>10</td><td>0</td><td>LG</td><td>GPCR 전이상태 구조 예측으로 로봇 무관함.</td></tr>
<tr><td>599</td><td><a href='https://arxiv.org/abs/2612.05830'>Prediction-to-Pathway Tracing: Explainable Pan-Cancer Classification and Biological Interpretation of Transcriptomic Profiles</a></td><td>10</td><td>0</td><td>LG</td><td>전사체 암 분류 설명 평가로 로봇 무관함.</td></tr>
<tr><td>600</td><td><a href='https://arxiv.org/abs/2612.06081'>Can Registry Revision Histories Improve Point-in-Time Forecasts of Clinical Trial Progression?</a></td><td>10</td><td>0</td><td>LG</td><td>임상시험 registry 이력 기반 예측으로 로봇 무관함.</td></tr>
<tr><td>601</td><td><a href='https://arxiv.org/abs/2612.06178'>Wind2Damage: Physics-Informed Dual-Task Learning for Pre-Landfall Prediction of Hurricane Wind-Induced Building Damage</a></td><td>10</td><td>0</td><td>LG</td><td>허리케인 피해 예측 응용 논문이라 로보틱스와 무관함.</td></tr>
<tr><td>602</td><td><a href='https://arxiv.org/abs/2612.04731'>A Neuro-Symbolic Framework for Knowledge Graph Construction from Text</a></td><td>10</td><td>0</td><td>NLP</td><td>지식 그래프 구축 neuro-symbolic 파이프라인이며 무관함.</td></tr>
<tr><td>603</td><td><a href='https://arxiv.org/abs/2612.04878'>A Knowledge-Base-Grounded Framework for Task-Agnostic Semantic Communication via In-Context LLM Decoding</a></td><td>10</td><td>0</td><td>NLP</td><td>semantic communication에 LLM을 쓰는 통신 분야 연구이며 무관함.</td></tr>
<tr><td>604</td><td><a href='https://arxiv.org/abs/2612.05176'>SQLConsensus: Confidence Estimation in Text-to-SQL from Structural and Execution Agreement</a></td><td>10</td><td>0</td><td>NLP</td><td>Text-to-SQL 신뢰도 추정이며 무관함.</td></tr>
<tr><td>605</td><td><a href='https://arxiv.org/abs/2612.05410'>Learning to Speak Before Learning to Read: Conversational Speech Pretraining for Text-to-Speech</a></td><td>10</td><td>0</td><td>NLP</td><td>대화 음성 사전학습 TTS 모델이며 무관함.</td></tr>
<tr><td>606</td><td><a href='https://arxiv.org/abs/2612.05507'>VAI-1.3: Sovereign Vietnamese LLMs through Frontier-Scale Post-Training</a></td><td>10</td><td>0</td><td>NLP</td><td>베트남어 LLM 후학습 파이프라인 보고이며 무관함.</td></tr>
<tr><td>607</td><td><a href='https://arxiv.org/abs/2612.05670'>Heard but Not Spoken: Locating and Mitigating the Paralinguistic Bottleneck in Spoken Language Models with Warning-Elicited Preference Training</a></td><td>10</td><td>0</td><td>NLP</td><td>음성 언어 모델의 paralinguistic 병목 분석이며 무관함.</td></tr>
<tr><td>608</td><td><a href='https://arxiv.org/abs/2612.05544'>MarketingSynth: Grounding and Calibrating Synthetic Audiences for Marketing Research</a></td><td>10</td><td>0</td><td>NLP</td><td>마케팅 합성 청중 연구로 robotics 무관함</td></tr>
<tr><td>609</td><td><a href='https://arxiv.org/abs/2612.05682'>Same Request, Another Script, Opposite Verdicts: LLM Safety Judges on Script-Swapped Jailbreaks</a></td><td>10</td><td>0</td><td>NLP</td><td>문자 체계 교체 jailbreak 판정 분석으로 robotics 무관함</td></tr>
<tr><td>610</td><td><a href='https://arxiv.org/abs/2612.05792'>Plato: A Conversational Multimodal Chatbot for Real-World Meal Logging and Nutrition Analysis</a></td><td>10</td><td>0</td><td>Multimodal</td><td>식사 기록 멀티모달 챗봇 응용으로 robotics 무관함</td></tr>
<tr><td>611</td><td><a href='https://arxiv.org/abs/2612.05946'>From Static Portfolios to Online Switching: Robust MaxSAT Stochastic Local Search with Trajectory-Aware Selection</a></td><td>10</td><td>0</td><td>LG</td><td>MaxSAT 지역 탐색 solver 선택으로 robotics 무관함</td></tr>
<tr><td>612</td><td><a href='https://arxiv.org/abs/2612.05332'>Redefining Emergency Spinal Imaging Pathways: A Feasibility Study using Synthetic MRI from CT in the Diagnosis of Cauda Equina Syndrome</a></td><td>8</td><td>0</td><td>CV</td><td>척추 MRI 합성 의료 연구임.</td></tr>
<tr><td>613</td><td><a href='https://arxiv.org/abs/2612.05340'>MechParser: A Vision-Language Framework for Parsing Chemical Reaction Mechanism Diagrams</a></td><td>8</td><td>0</td><td>Multimodal</td><td>화학 반응 도식 parsing임.</td></tr>
<tr><td>614</td><td><a href='https://arxiv.org/abs/2612.05558'>CLIFO: A clinically guided foundation model for multi-level analysis of retinal optical coherence tomography</a></td><td>8</td><td>0</td><td>CV</td><td>망막 OCT foundation model임.</td></tr>
<tr><td>615</td><td><a href='https://arxiv.org/abs/2612.05576'>Gated Fusion of DINOv3 and Radiomics for Clear Cell Renal Carcinoma Classification</a></td><td>8</td><td>0</td><td>CV</td><td>신장암 분류 의료 연구임.</td></tr>
<tr><td>616</td><td><a href='https://arxiv.org/abs/2612.05585'>Radiomics Fusion with LingBot-Vision for Clear Cell Renal Carcinoma Classification</a></td><td>8</td><td>0</td><td>CV</td><td>신장암 분류 의료 연구임.</td></tr>
<tr><td>617</td><td><a href='https://arxiv.org/abs/2612.06186'>Differentiable 3D Quantum Transport Beyond Potentials</a></td><td>8</td><td>0</td><td>LG</td><td>나노소자 양자 수송 미분 solver라 무관함.</td></tr>
<tr><td>618</td><td><a href='https://arxiv.org/abs/2612.04743'>FonBench: A Tone-Aware Benchmark for Fongbe Speech Recognition</a></td><td>8</td><td>0</td><td>NLP</td><td>Fongbe 음성인식 leaderboard이며 로보틱스와 무관함.</td></tr>
<tr><td>619</td><td><a href='https://arxiv.org/abs/2612.04885'>When LLMs Speak for Groups: Demographic Misrepresentation in Synthetic Survey Responses</a></td><td>8</td><td>0</td><td>NLP</td><td>LLM 합성 설문 응답의 집단 왜곡 분석이며 무관함.</td></tr>
<tr><td>620</td><td><a href='https://arxiv.org/abs/2612.04941'>NaijaWeb: Advancing Pretraining for Low-Resource Nigerian Languages with a Quality-Filtered Web Corpus</a></td><td>8</td><td>0</td><td>NLP</td><td>나이지리아 언어 웹 코퍼스 구축이며 무관함.</td></tr>
<tr><td>621</td><td><a href='https://arxiv.org/abs/2612.05012'>Beyond Refusal: Auditing Internal Representations After Safety Fine-Tuning in Romanized Hindi</a></td><td>8</td><td>0</td><td>NLP</td><td>로마자 힌디어 안전 파인튜닝 내부 표현 감사이며 무관함.</td></tr>
<tr><td>622</td><td><a href='https://arxiv.org/abs/2612.05046'>Romanized Hindi Reveals a Model-Dependent Safety Asymmetry in Open-Weight Language Models</a></td><td>8</td><td>0</td><td>NLP</td><td>로마자 힌디어 안전성 비대칭 평가이며 무관함.</td></tr>
<tr><td>623</td><td><a href='https://arxiv.org/abs/2612.05132'>Training-Free Improvement with Translation-Instruction Soft-Token Injection for Indonesian Retrieval Augmented Generation</a></td><td>8</td><td>0</td><td>NLP</td><td>인도네시아어 임베딩 입력 개입이며 무관함.</td></tr>
<tr><td>624</td><td><a href='https://arxiv.org/abs/2612.05198'>Paxa PoopeyASR: A Syllable-Rate Speech Recognizer for Thai and English</a></td><td>8</td><td>0</td><td>NLP</td><td>태국어 음성인식기 기술 보고이며 무관함.</td></tr>
<tr><td>625</td><td><a href='https://arxiv.org/abs/2612.05245'>Adaptive Synchronous Text Stream Refinement via Monotonic Latency-Aware Training</a></td><td>8</td><td>0</td><td>NLP</td><td>텍스트 스트림 정제 모델이며 무관함.</td></tr>
<tr><td>626</td><td><a href='https://arxiv.org/abs/2612.05348'>CETaD: Contradiction Extraction from Textual Data using Siamese Network Embeddings</a></td><td>8</td><td>0</td><td>NLP</td><td>텍스트 모순 문장쌍 추출이며 로보틱스와 무관함.</td></tr>
<tr><td>627</td><td><a href='https://arxiv.org/abs/2612.05492'>Learning to Understand In-Group Language through Simulation</a></td><td>8</td><td>0</td><td>NLP</td><td>집단 내 은어 이해를 위한 시뮬레이션 학습이며 무관함.</td></tr>
<tr><td>628</td><td><a href='https://arxiv.org/abs/2612.05728'>Enhanced Two-Phase Membership Inference Attacks on Large Language Models</a></td><td>8</td><td>0</td><td>NLP</td><td>LLM 멤버십 추론 공격이며 무관함.</td></tr>
<tr><td>629</td><td><a href='https://arxiv.org/abs/2612.05742'>Second Opinions or Echoes? Measuring Shared Errors Across LLM Peer Review Stages</a></td><td>8</td><td>0</td><td>NLP</td><td>LLM 논문 리뷰 오류 상관 분석이며 무관함.</td></tr>
<tr><td>630</td><td><a href='https://arxiv.org/abs/2612.05780'>VALAA: Learning When to Trust Annotations in LLM-based Active Learning for Information Extraction</a></td><td>8</td><td>0</td><td>NLP</td><td>정보 추출용 LLM active learning이며 무관함.</td></tr>
<tr><td>631</td><td><a href='https://arxiv.org/abs/2612.06215'>On the use and limitations of large language models in historical scholarship</a></td><td>8</td><td>0</td><td>NLP</td><td>역사 연구에서 LLM 사용 논의로 robotics 무관함</td></tr>
<tr><td>632</td><td><a href='https://arxiv.org/abs/2612.04545'>Intelligence as a Resource</a></td><td>8</td><td>0</td><td>LG</td><td>AI 안전 개념 논의 에세이로 robotics 무관함</td></tr>
<tr><td>633</td><td><a href='https://arxiv.org/abs/2612.05532'>Detecting Student Misalignment through the Analysis of Interactions with an Educational Chatbot</a></td><td>8</td><td>0</td><td>NLP</td><td>교육 챗봇 학생 이탈 탐지로 robotics 무관함</td></tr>
<tr><td>634</td><td><a href='https://arxiv.org/abs/2612.05538'>Implementation Variability Makes Sepsis-3 an Inconsistent Measuring Model for Early AI Prediction on Clinical Data</a></td><td>8</td><td>0</td><td>LG</td><td>Sepsis-3 라벨 변동성 분석으로 robotics 무관함</td></tr>
<tr><td>635</td><td><a href='https://arxiv.org/abs/2612.05542'>Mathematical AI-Feedback Map: Making Expert Diagnostic Reasoning Visible in Engineering Mathematics Assessment</a></td><td>8</td><td>0</td><td>NLP</td><td>수학 평가 피드백 도구 교육 연구로 robotics 무관함</td></tr>
<tr><td>636</td><td><a href='https://arxiv.org/abs/2612.06014'>Cheap Date? Measuring The Cost of Agentic AI Romance Scam</a></td><td>8</td><td>0</td><td>NLP</td><td>AI 로맨스 스캠 비용 분석으로 robotics 무관함</td></tr>
<tr><td>637</td><td><a href='https://arxiv.org/abs/2612.06239'>Multi-View Representation Learning for Regional Opportunity Spaces and Industrial Path Development</a></td><td>6</td><td>0</td><td>LG</td><td>지역 산업 경제 분석 응용이라 무관함.</td></tr>
<tr><td>638</td><td><a href='https://arxiv.org/abs/2612.05214'>Global Patterns of English: Accent Variation and Language Relationships in Self-Supervised Speech Representations</a></td><td>6</td><td>0</td><td>NLP</td><td>음성 표현의 영어 억양 분석이며 무관함.</td></tr>
<tr><td>639</td><td><a href='https://arxiv.org/abs/2612.05509'>PharmkGPT A KG Enhanced RAG Framework for Reliable Biomedical Question Answering in Alzheimer&#x27;s and Delirium</a></td><td>6</td><td>0</td><td>NLP</td><td>생의학 KG-RAG 질의응답이며 무관함.</td></tr>
<tr><td>640</td><td><a href='https://arxiv.org/abs/2612.05680'>Guará 0.8B: A Small Language Model for Brazilian Contexts</a></td><td>6</td><td>0</td><td>NLP</td><td>브라질 포르투갈어 소형 언어모델 보고이며 무관함.</td></tr>
<tr><td>641</td><td><a href='https://arxiv.org/abs/2612.05725'>SensiDiff: Distilling Structured Text Comparison into Encoder Models</a></td><td>6</td><td>0</td><td>NLP</td><td>교차언어 텍스트 비교 encoder distillation이며 무관함.</td></tr>
<tr><td>642</td><td><a href='https://arxiv.org/abs/2612.05791'>Words or Contexts? What Word-Level Labels Built from Surprisal Trajectories Measure</a></td><td>6</td><td>0</td><td>NLP</td><td>surprisal 궤적 라벨의 신뢰도 분석이며 무관함.</td></tr>
<tr><td>643</td><td><a href='https://arxiv.org/abs/2612.05816'>Vocabulary Adaptation for Modeling Cross-Lingual Transfer in Second Language Models</a></td><td>6</td><td>0</td><td>NLP</td><td>제2언어 모델의 어휘 적응 연구이며 무관함.</td></tr>
<tr><td>644</td><td><a href='https://arxiv.org/abs/2612.05382'>Privacy-Preserving Classification of German Thoracic CT Reports Under Resource Constraints Using Large Language Models and Fine-Tuned Encoders</a></td><td>5</td><td>0</td><td>NLP</td><td>독일어 CT 보고서 분류이며 무관함.</td></tr>
<tr><td>645</td><td><a href='https://arxiv.org/abs/2612.05774'>A Traceable, Machine-Checkable RACI Matrix for the Lifecycle of Predictive, Generative and Agentic AI Systems</a></td><td>5</td><td>0</td><td>NLP</td><td>AI 책임 RACI 워크북으로 robotics 무관함</td></tr>
<tr><td>646</td><td><a href='https://arxiv.org/abs/2612.05852'>Using Decision Trees and Neural Networks to assess risk factors towards mediation of IP-related disputes</a></td><td>5</td><td>0</td><td>LG</td><td>IP 분쟁 조정 위험 요인 분석으로 robotics 무관함</td></tr>
<tr><td>647</td><td><a href='https://arxiv.org/abs/2612.06141'>USC AIHub: Design and Empirical Characterization of Shared Generative AI Infrastructure for Higher Education</a></td><td>5</td><td>0</td><td>LG</td><td>대학 생성형 AI 인프라 사례로 robotics 무관함</td></tr>
<tr><td>648</td><td><a href='https://arxiv.org/abs/2612.06172'>Style or Signature? Emoji Fingerprints of AI Coding Agents in Pull Requests</a></td><td>5</td><td>0</td><td>NLP</td><td>PR 이모지 지문 분석으로 robotics 무관함</td></tr>
<tr><td>649</td><td><a href='https://arxiv.org/abs/2612.05528'>Do Fandoms Have a Voice? Tracing Stylistic Conventions Across Fan Communities and Genre Norms</a></td><td>4</td><td>0</td><td>NLP</td><td>팬픽션 문체 분석이며 무관함.</td></tr>
<tr><td>650</td><td><a href='https://arxiv.org/abs/2612.05667'>A Legion of Unruly Robots! A Honeypot Audit of Generative AI Chatbot Services&#x27; Compliance with robots.txt</a></td><td>4</td><td>0</td><td>NLP</td><td>챗봇의 robots.txt 준수 감사이며 로보틱스와 무관함.</td></tr>
<tr><td>651</td><td><a href='https://arxiv.org/abs/2612.05772'>CommonsWire: A Maintained, Rights-Checked Corpus of Openly Licensed News in 50 Languages</a></td><td>4</td><td>0</td><td>NLP</td><td>오픈 라이선스 뉴스 코퍼스 구축이며 무관함.</td></tr>
</tbody></table>

</details>
