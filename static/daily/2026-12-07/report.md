# 오늘의 arXiv Top 15: 2026-12-07 (월)

> 대상: cs.CV, cs.LG, cs.RO, cs.CL, cs.AI 의 **New submissions 전수 평가**

**신규 논문 수: 전체 511편 → 중복 제거 후 511편 (이번 평가 대상 511편)**

| 카테고리 | New submissions |
|---|---|
| cs.CV | 188 |
| cs.LG | 128 |
| cs.RO | 61 |
| cs.CL | 45 |
| cs.AI | 89 |

---

## Top 15

### 1. $Ψ_{0.1}$: A Steerable Humanoid VLA Model for Long-Horizon Loco-Manipulation (85점)

[arXiv](https://arxiv.org/abs/2612.06431) · [PDF](https://arxiv.org/pdf/2612.06431) · [alphaXiv](https://www.alphaxiv.org/abs/2612.06431) · [프로젝트 페이지](https://psi-lab.ai/Psi01/)

- **저자**: Hongyi Jing, Jionghao Wang, Songlin Wei, Weiduo Yuan, Liang Heng, Haoyi Lin, Yunwan Fu, Junsoo Kim 외 7명
- **분야**: VLA · robotics relevance 10/10 · 1차 스크리닝 84점
- **학회**: ICLR 양식 (추정) · 근거: 제목 전체 대문자, 1단 구성
- **읽은 원문**: PDF 전문

> image world model이 2.4초 뒤 장면 이미지를 그리고, VLA가 그 이미지를 목표로 삼아 휴머노이드 전신 동작을 냄. 따로 시연한 실로봇 과제 5개를 잇는 약 5분 routine에서 task progress가 가장 강한 baseline의 72.2%에서 84.8%로 오름.

**무슨 문제인가**

VLA는 현재 관측과 언어 지시만 보고 행동을 내므로, 처음 보는 물체나 배치에서는 지시를 무시하고 학습 때 본 동작을 되풀이하는 경향이 있음. 미래 영상을 함께 생성하는 world action model(WAM)은 일반화가 낫다고 알려졌지만, 예측한 미래가 출력에만 있어 행동을 간접적으로만 이끎. 영상 생성은 느려서 실시간으로 걷고 조작해야 하는 휴머노이드에 그대로 쓰기 어려움. 저자는 현재 관측 옆에 미래 이미지를 입력으로 넣어 행동을 이끄는 능력을 explicit steerability라 부르고, 이를 휴머노이드 장기 과제에서 보이려 함.

**어떻게 푸나**

Ψ0.1은 predictor, planner, controller 세 부분으로 나뉨. predictor에서는 먼저 Qwen3-VL-4B 기반 subtask predictor가 현재 이미지, 전체 지시, 지금까지 시작한 subtask 목록을 보고 계속할지 다음 subtask로 넘어갈지 정함. 이어 Cosmos3-Nano 기반 image world model이 현재 이미지, subtask 문장, 시간 간격 Δt를 받아 Δt초 뒤의 이미지 한 장을 생성함. planner는 기존 휴머노이드 VLA Ψ0의 구조(Qwen3-VL-2B + flow matching action expert)에 미래 이미지 입력을 더한 것임. planner의 VLM은 EgoDex(사람 1인칭 조작 영상 모음) 829시간에서 두 시점 사이의 손 동작을 예측하도록 사전학습함. 두 시점의 간격이 1~4초로 바뀌면 예측할 행동 길이도 10~40 step으로 바뀜(variable-length action chunk). 출력 행동은 SONIC(전신 모션을 64차원 token으로 받아 29개 관절 목표로 바꾸는 whole-body controller)의 motion token과 손 관절 목표, 목 관절 목표로 이루어짐. 실행 시 world model은 0.8초마다 2.4초 뒤 이미지를 새로 만들고, planner는 가장 최근 이미지를 보고, 앞 chunk를 실행하는 동안 다음 chunk를 이어 붙여 만드는 Real-Time Chunking으로 끊김 없이 행동을 냄.

**결과**

- planner ablation은 과제당 20회(in-domain 10회 + 새 물체·배치 10회)로 평가함. 같은 Ψ0 VLM에 미래 이미지 입력만 더해도 tabletop pick-and-place(PnP) 성공이 3/20에서 11/20, 전신 PnP가 4/20에서 9/20으로 오름. 고정 길이 행동으로 사전학습하면 10/20, 9/20(tabletop, 전신 순)임. variable-length 사전학습은 14/20, 13/20이고, 휴머노이드 post-training까지 더한 전체 모델은 15/20, 16/20임.
- 실로봇 과제 7개(물건 집어 옮기기 2개 + 집안일 5개) 전체에서 저자는 새 물체·배치 조건 성공률이 가장 강한 baseline보다 25%, 과제 사이 전환 진행도가 43% 높다고 보고함. 이 값이 퍼센트포인트 차이인지 상대 비율인지는 본문에 밝히지 않음. 비교 대상은 Ψ0, GR00T N1.7, Cosmos3, DiT4DiT이며 모두 같은 데이터로 40,000 step fine-tuning함. 새 조건은 설정당 6회만 평가함.
- 과제별로 40개씩 따로 시연한 집안일 5개를 이어 하는 routine(10회 실행)에서 task progress가 84.8%임. baseline 중 가장 높은 Cosmos3는 72.2%임. 사람 도움 없이 끝까지 완주한 비율은 Ψ0.1이 30%, baseline은 모두 0%임.
- 실로봇 rollout 618회 로그를 분석하니 약 89%에서는 문제가 없었음. 흐리거나 잘못된 미래 이미지를 planner가 그대로 따라 실패한 경우가 약 4%로 가장 큰 오류 유형임.

**한계**

모든 실험이 Unitree G1 한 대와 한 가정 환경에서 이루어졌고, 새 조건은 설정당 6회라 성공률 차이의 통계적 근거가 약함. subtask predictor는 subtask 성공 여부를 확인하지 않아 잡기를 놓쳐도 다음 단계로 넘어가고, 그 뒤의 미래 이미지는 이 오류를 고치지 못함. 과제 순서를 바꾸는 early transition은 시연 1개를 더해 2,000 step 추가 fine-tuning한 결과라 zero-shot이 아니며, 코드 공개 여부는 본문에서 확인 불가임.

**누리랩 연구와의 연결**

- world model이 만든 미래 이미지를 VLA의 입력 목표로 쓰는 구조라, world model 기반 test-time planning을 VLA에 붙이는 연구의 직접 비교 대상임. 미래 이미지와 실제 관측이 어긋나는 순간을 failure detection 신호로 쓸 수 있는지 확인해 볼 만함.
- 부록의 실패 원인 분류(미래 이미지 오류, subtask 선택 오류, 행동 오류, 실행 오류)와 subtask 목록을 memory로 쓰는 방식은 failure diagnosis·recovery와 robot memory 연구에 그대로 가져다 쓸 수 있는 틀임.

*대표 그림: 측정 결과가 아니라 방법 구조를 그린 그림임. 위쪽은 지시와 현재 관측에서 미래 이미지를 만드는 predictor, 사람·휴머노이드 영상으로 학습하는 planner, SONIC controller로 이어지는 흐름을 보임. 아래쪽은 subtask 전환 예시와, 같은 관측에서 지시와 Δt(0.8·2.0·4.0초)를 바꿔 생성한 미래 이미지를 보임.*

---

### 2. DejaVenu: Metric-Free Dynamic Spatial Memory for Mobile Robots in Changing Environments (78점)

[arXiv](https://arxiv.org/abs/2612.06469) · [PDF](https://arxiv.org/pdf/2612.06469) · [alphaXiv](https://www.alphaxiv.org/abs/2612.06469) · [프로젝트 페이지](https://ai4ce.github.io/DejaVenu/) · [코드](https://github.com/ai4ce/DejaVenu)

- **저자**: Juexiao Zhang, Luca Macesanu, Yanheng Zhu, Mohammed K Imam, Yaxi Wang, Greta Perez-Haiek, Prem Sukhadwala, Xinhao Liu 외 2명
- **분야**: Navigation · robotics relevance 9/10 · 1차 스크리닝 76점
- **읽은 원문**: PDF 전문

> 로봇의 공간 기억을 3D 지도 없이 RGB 장면 feature로 묶은 장소 graph로 만들고, 장소를 다시 찾을 때마다 물체가 아직 있는지 기록함. 물체가 바뀌는 실제 장면 benchmark에서 물체 상태 판정 Macro-F1이 가장 강한 baseline보다 14.3점 높음.

**무슨 문제인가**

오래 돌아다니는 로봇은 물체가 옮겨지거나 사라진 뒤에도 어디에 무엇이 있었고 지금은 어떤지 답할 수 있어야 함. 기존 방법은 SLAM으로 만든 dense 3D 지도 위에 open-vocabulary 의미 정보를 붙임. 이 방식은 pose와 depth 오차가 쌓이면 그 위의 의미 정보도 함께 틀어지고, 장면이 바뀔 때 갱신 비용이 큼. 지도 없이 장소를 잇는 기존 topological graph는 장소 안의 물체가 시간에 따라 어떻게 바뀌는지를 기록하지 않음.

**어떻게 푸나**

DejaVenu는 pose·depth 없이 RGB 영상만 받아 place cell(장소 하나를 나타내는 노드)들의 graph를 만듦. 각 프레임은 visual place recognition encoder인 SALAD로 장소 embedding이 되고, 지금 있는 cell과 cosine 유사도가 0.7 이상이면 그 cell에 배정됨. 유사도가 0.7 아래로 내려가면 저장된 모든 cell과 비교해 loop closure를 찾고, 맞는 cell이 없으면 새 cell을 만들어 직전 cell과 edge로 이음. 한 cell에 머무는 동안 SAM 2로 자른 물체를 SigLIP으로 encoding해 모으고, 떠날 때 비슷한 것끼리 묶어 그 cell의 물체 목록에 합침. 방문이 끝나면 목록의 물체마다 이번에 보였으면 1, 안 보였으면 0을 visit history에 붙임. 질의에는 text embedding으로 물체를 찾고 visit history의 마지막 bit로 지금 있음·사라짐을 답함. 길 찾기는 graph 최단 경로의 keyframe을 local navigation policy에 image subgoal로 넘김.

**결과**

- DejaZoo(저자가 만든 실제 benchmark: 실내외 12개 장면을 세 번씩 돌며 그 사이에 물체를 추가·제거·이동)의 test 장면 9개에서 물체 상태 판정을 잼. 세 클래스(본 적 없음·있음·사라짐) Macro-F1이 DejaVenu 74.06, 가장 강한 baseline인 DepthAnything3(RGB 영상만으로 3D를 재구성하는 방법) 기반 지도는 59.72임. 모든 방법이 같은 SAM 2·SigLIP 앞단을 씀.
- 차이는 사라진 물체 판정에서 가장 큼. 사라짐 F1이 DejaVenu 57.47, LiDAR SLAM 지도 baseline 25.00, topological baseline RoboHop과 SuperMap 0.00임. 이 LiDAR SLAM 지도는 RGB·depth·IMU를 모두 쓰고 방문 회차 사이의 경계도 미리 받음. 물체 검색 Top-1 정확도는 70.7%로, 이 LiDAR 지도의 75.3%보다 낮음.
- GOAT-Bench(시뮬레이션 실내에서 여러 목표를 차례로 찾아가는 navigation benchmark) Val Unseen에서 GPT-4o agent의 기억만 바꿔 넣음. 성공률은 ground-truth depth·pose로 만든 3D-Mem과 같은 69.1%임. SPL(경로 길이로 가중한 성공률)은 DejaVenu 49.5, 3D-Mem 48.9임.
- 실로봇 2대에 navigation policy 3개를 붙여 시험함. 바퀴 로봇의 NoMaD는 90도 넘는 회전 경로에서 성공이 0/10에서 7/10으로 오름. 사족 로봇 Go2의 MASt3R-Nav는 loop가 있는 경로 4개에서 성공이 0/4에서 4/4로 오름.

**한계**

장소를 다시 찾았을 때 물체가 안 보이면 사라졌다고 기록하므로, 가려지거나 검출되지 않은 물체도 사라짐으로 판정될 수 있음. 지도 정보가 없어 충돌 회피나 manipulation에 필요한 정밀 기하는 제공하지 않음. 실로봇 실험은 경로당 4~10회 시도 규모임. DejaZoo 데이터와 코드는 공개됨.

**누리랩 연구와의 연결**

- 장소 단위로 물체의 방문별 관측 기록을 남기는 방식은 robot memory와 scene graph 연구에서 시간에 따른 물체 변화를 다루는 비교 대상이 됨.
- 0 bit가 가림과 실제 제거를 구분하지 못하는 문제는 active perception으로 다시 보러 가서 확인하는 연구 주제로 이어짐.

*대표 그림: 측정 결과가 아니라 방법 구조를 그린 그림임. 왼쪽은 장면 위에 place cell 노드와 이동 순서 edge를 그린 graph이고, 오른쪽은 현재 장소 찾기, 방문 중 물체 묶기, 물체별 visit history 갱신(보임 1, 안 보임 0) 세 단계를 보여 줌.*

---

### 3. DOLA: Latent Action Representation Learning from Delta Observations (76점)

[arXiv](https://arxiv.org/abs/2612.06391) · [PDF](https://arxiv.org/pdf/2612.06391) · [alphaXiv](https://www.alphaxiv.org/abs/2612.06391) (요약 있음) · [프로젝트 페이지](https://dola-ssl.github.io)

- **저자**: Zichen Jeff Cui, Gaoyue Zhou, Pierrick Rugery, Hengkai Pan, Bowen Tan, Yann LeCun, Lerrel Pinto
- **분야**: VLA · robotics relevance 9/10 · 1차 스크리닝 74점
- **학회**: ICLR 양식 (추정) · 근거: 제목 전체 대문자, 1단 구성
- **읽은 원문**: PDF 전문

> 행동 라벨 없는 영상과 소량의 라벨 궤적에서 latent action을 뽑을 때, 연속 프레임 embedding의 차이만 inverse dynamics model에 넣도록 구조를 고정함. MimicGen Stack(블록 쌓기)에서 latent policy(latent action을 예측하도록 학습한 policy) 성공률이 47M 파라미터로 90%여서, 710M인 DreamDojo의 82%보다 높음.

**무슨 문제인가**

latent action model(LAM)은 행동 라벨 없는 영상에서 행동 표현을 학습해, 라벨이 붙은 로봇 데이터보다 훨씬 많은 영상을 쓰려는 방법임. 보통은 두 관측 사이의 latent를 좁은 bottleneck에 통과시켜 다음 프레임을 복원하게 하고, 그 latent가 행동을 담기를 기대함. 하지만 무엇이 행동 정보이고 무엇이 장면 상태인지는 구조로 정해 주지 않음. 또 LAM마다 평가 방식이 달라, latent action 자체가 얼마나 좋은 표현인지 같은 조건에서 비교하기 어려웠음.

**어떻게 푸나**

DOLA(Delta-Observation Latent Actions)는 처음부터 학습하는 ResNet-34 encoder로 각 프레임을 embedding으로 바꿈. 이웃한 두 프레임 embedding의 차이(delta)를 만들고, 양방향 transformer인 IDM(inverse dynamics model)이 8프레임 창의 delta 열을 128차원 latent action으로 바꿈. 인과 transformer인 FDM(forward dynamics model)은 첫 embedding과 latent action 열로 이후 embedding을 자기회귀로 예측하고, 목표 embedding에는 stop-gradient를 걸어 collapse를 막음. 행동 라벨이 있는 일부 궤적에서는 linear action head가 latent를 실제 행동으로 바꾸도록 MSE를 줌. encoder, IDM, FDM, action head를 이 두 손실과 covariance 정규화를 더한 하나의 목적함수로 함께 학습함. 평가는 고정된 latent에서 실제 행동을 선형 회귀로 맞춘 오차(linear probe MSE)와, latent를 예측하도록 학습한 policy의 과제 성능 두 가지로 함.

**결과**

- 시뮬레이션 4개 환경(Push-T: T자 블록 밀기, LIBERO 90/10: 조작 과제 90개로 학습하고 새 과제 10개로 평가, MimicGen Stack: 블록 쌓기, VizDoom: 미로 길찾기)에서 linear probe MSE를 잼. 조작 3개에서 baseline LAM 8개보다 낮음(Push-T 0.01, LIBERO 0.10, MimicGen 0.17). VizDoom에서는 0.39로 DiLA 0.31, CoMo 0.38보다 높음.
- 고정된 LAM 위에서 학습한 latent policy 성능은 LIBERO 90/10에서 84%, MimicGen Stack에서 90%임. 가장 강한 baseline DreamDojo는 71%, 82%이고, 정답 행동으로 학습한 oracle은 90%, 92%임. Push-T에서는 목표 영역을 덮은 최종 비율 평균이 0.56으로 DreamDojo 0.57과 비슷함.
- delta 대신 원래 embedding을 IDM에 넣으면 linear probe MSE가 4개 환경 평균 0.25 오름. 두 프레임만 쓰는 조건에서 policy 성공률은 delta 입력이 MimicGen Stack 85%, 원래 embedding 입력이 20%임.
- 실제 Franka 로봇에서 과제와 무관한 무작위 팔 움직임 데이터로만 DOLA를 학습함. 상용 영상 생성기가 만든 밀기 계획을 그대로 실행해 물체 5개, 25회 중 21회(84%) 성공함. 이 25개 계획은 생성 영상 327개 중 골라 낸 것임.

**한계**

행동 라벨이 전혀 없으면 Push-T linear probe MSE가 0.84로, 평균 행동만 예측하는 기준선 1.10과 큰 차이가 없음. 즉 소량의 행동 라벨이 반드시 필요함. 실로봇 결과는 open-loop 실행이고, 성공률 숫자는 밀기 과제 하나뿐이며 나머지 과제는 사례로만 보임. 코드와 데이터는 공개 예정이라고만 적혀 있음.

**누리랩 연구와의 연결**

- 생성 영상을 world model의 계획으로 쓰고 DOLA를 행동 변환기로 붙이는 구조라서, world model 기반 inference-time planning의 실행 단계에 바로 쓸 수 있음. 실패 원인을 영상의 물리 오류와 IDM 오차로 나눠 보여, failure detection에서 어느 단계를 감시할지 알려 줌.
- 소량 라벨로 grounding한 latent action을 VLA의 행동 공간으로 쓰는 연구에서, linear probe와 latent policy를 함께 재는 평가 방식을 그대로 가져다 쓸 수 있음.

*대표 그림: 측정 결과가 아니라 방법 구조와 응용을 모은 개요 그림임. 위쪽은 encoder, feature 차이, IDM, FDM, linear head로 이어지는 학습 구조와 고정된 IDM 위의 latent policy를 그림. 오른쪽 막대는 4개 환경 평균 점수로 DOLA 0.82, DreamDojo 0.77이고, 아래는 생성 영상 계획 실행과 Panda 영상을 UR5e에서 재생한 예시임.*

*영상: [생성 영상 계획을 DOLA로 행동으로 바꿔 실제 Franka가 컵을 쌓는 실행 장면임.](https://blog-media.assets.alphaxiv.org/videos/01a24e4f-5374-7e46-a58c-f4fe8790af92/de418ac8-9e6a-43d4-a745-dd72280fdd32) (alphaXiv 요약에서 가져옴)*

---

### 4. A Simple World Action Model (75점)

[arXiv](https://arxiv.org/abs/2612.07966) · [PDF](https://arxiv.org/pdf/2612.07966) · [alphaXiv](https://www.alphaxiv.org/abs/2612.07966) · [프로젝트 페이지](https://haodong2000.github.io/FAR)

- **저자**: Haodong Li, Shaoteng Liu, Wei Huang, Tianyu Wang, Chongjian Ge, Shuai Yang, Chenzhi Liu, Zanyi Wang 외 5명
- **분야**: World Model · robotics relevance 9/10 · 1차 스크리닝 74점
- **읽은 원문**: PDF 전문

> 고정된 범용 시각 encoder의 feature에서 action chunk를 한 번의 forward pass로 바로 뽑는 FAR(feature-to-action regression)를 제안함. 미래 장면 생성과 반복 denoising 없이 LIBERO 평균 성공률 98.50%로 상위 world action model과 비슷하고, 지연은 약 5분의 1임.

**무슨 문제인가**

WAM(world action model)은 시각 world modeling을 써서 현재 관측으로부터 다음 action chunk를 예측하는 robot policy임. 기존 WAM은 사전학습 시각 모델을 로봇 도메인에 fine-tuning하고, 미래 장면을 생성하고(future imagination), action을 여러 번 denoising함. 이 세 장치는 계산이 무거워 추론 지연이 수백 ms에서 수천 ms에 이름. 학습 때 본 과제에서 다음 chunk만 예측하는 설정이라면 세 장치가 정말 필요한지는 따로 검증된 적이 없었음.

**어떻게 푸나**

FAR는 현재 RGB 관측과 과제 ID를 받아 다음 H개 action을 한 번의 forward pass로 출력함. 먼저 고정된 시각 encoder가 관측에서 여러 층의 feature를 뽑고, feature fuser가 이를 visual token 256개로 합침. 이 visual token 뒤에 값이 0인 action token H개를 이어 붙여 12-block action transformer에 넣음. 과제 ID embedding은 AdaLN(adaptive LayerNorm)으로 각 block을 조건화함. 마지막 H개 token을 MLP head가 action으로 바꿈. 학습은 시연 action과의 L1 loss 하나만 쓰고, 시각 encoder는 고정한 채 action model만 처음부터 학습함. encoder는 I-JEPA-H, V-JEPA2-H, DINOv3-H+, DINOv3-7B, 그리고 생성 모델 Wan2.2·MiniMaxH3·FLUX.2 Klein의 VAE encoder까지 7종을 비교함. 배포 때는 CUDA Graphs와 선택적 compile(작은 연산을 묶어 GPU kernel 수를 줄임)을 써서 출력을 bit 단위로 같게 유지하면서 지연을 줄임.

**결과**

- LIBERO(시뮬레이션 단일 팔 조작 과제 40개, 2,000 episode)에서 FAR(I-JEPA-H)의 평균 성공률은 98.50%임. 미래 장면을 생성하는 기존 WAM인 LaWAM 98.80%, FasterWAM 98.75%와 비슷함. H100 기준 지연은 46.74 ms로 LaWAM 232.69 ms, FasterWAM 428.86 ms보다 짧음.
- RoboTwin 2.0(시뮬레이션 양팔 조작 과제 50개, Clean·Random 조건, 10,000 episode)에서 FAR(DINOv3-H+)의 평균 성공률은 93.00%임. 가장 높은 baseline인 ImageWAM 93.45%와 비슷하고, 지연은 59.82 ms 대 314.73 ms임.
- 가속을 적용한 FAR(I-JEPA-H)는 I/O를 빼고 LIBERO에서 5.70 ms임. 비교 대상은 FasterWAM에 one-step action distillation과 비동기 실행을 더한 RealtimeWAM 변형으로, 저자가 아는 가장 빠른 기존 WAM 중 하나임. 같은 조건에서 15.59 ms이고, 성공률은 FAR 98.50% 대 RealtimeWAM 98.70%임.
- 실로봇 과제는 1개로, Unitree G1이 컨베이어 위에서 움직이는 컵을 잡아 듦. 속도별 20회 시도에서 FAR(I-JEPA-H)는 3.0 cm/s에서 16회, 6.0 cm/s에서 12회 성공함. 6.0 cm/s에서 기존 WAM인 FastWAM(FasterWAM과 다른 모델)과 π0.5는 0회임.

**한계**

과제 ID로 조건화하고 학습 때 본 과제만 평가하므로, 언어 지시나 처음 보는 과제로의 일반화는 다루지 않음. LIBERO Long(긴 과제 모음)에서는 96.00%로 LaWAM·Cosmos Policy의 98.00%보다 낮아, 긴 과제에서도 세 장치가 필요 없다고는 저자도 주장하지 않음. 실로봇은 컨베이어 파지 과제 1개뿐이고, 본문에는 프로젝트 페이지만 있고 코드 공개 여부는 적혀 있지 않음.

**누리랩 연구와의 연결**

- 학습 때 본 과제에서는 future imagination 없이 고정 feature 회귀만으로 상위 WAM과 비슷한 성능이 나옴. world model을 policy에 넣는 연구라면, 학습 때 본 과제에서는 이 고정 feature 회귀 baseline보다 나은지 먼저 보여야 함.
- 6 ms 안팎의 저지연 실행기를 느린 상위 추론기와 나누는 구조를 저자가 향후 과제로 제시함. VLA의 long-horizon planning과 저수준 실행을 나누는 설계에 그대로 이어짐.

*대표 그림: 측정 결과가 아니라 FAR의 방법 구조를 그린 그림임. 고정된 vision model이 현재 관측에서 multi-layer feature를 뽑고, task ID를 받은 action model만 L1 loss로 학습해 action chunk를 한 번에 출력하는 흐름을 보여 줌.*

---

### 5. TRACE: Tracking Intra- and Inter-Chunk Evolution via Action-to-Action Attention for VLA Failure Detection (74점)

[arXiv](https://arxiv.org/abs/2612.06941) · [PDF](https://arxiv.org/pdf/2612.06941) · [alphaXiv](https://www.alphaxiv.org/abs/2612.06941)

- **저자**: Mingxiang Shen, Tianhao Lyu, Yutong Fu, Yuting Chen, Qingchen Li, Guanglei Ding, Jiajia Chen, Yijia Zhang 외 2명
- **분야**: VLA · robotics relevance 10/10 · 1차 스크리닝 80점
- **읽은 원문**: PDF 전문

> VLA의 action expert 안에서 미래 행동끼리 주고받는 attention map을 chunk마다 모아, 그 변화 양상으로 실행 중 실패를 감지함. π0.5의 LIBERO-10 처음 보는 과제에서 실패 판별 AUC를 가장 강한 baseline의 0.897에서 0.964로 올림.

**무슨 문제인가**

π0 같은 flow-matching VLA는 물건을 잘못 잡거나 멈추거나 부딪혀도 스스로 알아채지 못하고 같은 시도를 되풀이함. 그래서 실행 중에 실패를 바로 알려 주는 online detector가 필요함. 외부 VLM으로 화면을 판정하는 방법은 무겁고 실패가 눈에 보인 뒤에야 반응하며, 행동을 여러 번 샘플링하는 방법은 계산이 많이 듦. policy 내부 feature를 쓰는 SAFE 같은 방법은 가볍지만, chunk 하나를 벡터 하나로 압축하므로 한 chunk 안의 미래 행동끼리의 관계를 버림.

**어떻게 푸나**

TRACE(Tracking Intra- and Inter-Chunk Evolution)는 policy가 action chunk를 만들 때 이미 계산하는 action-to-action attention map을 입력으로 씀. action chunk는 robot이 다음 replanning 전까지 실행할 미래 행동 묶음이고, map의 (i, j) 칸은 t+i 행동과 t+j 행동이 서로 얼마나 attention을 주는지임. 저자들은 성공 rollout에서는 map의 질량 중심이 step마다 원점 쪽으로 꾸준히 옮겨 가고, 실패 rollout에서는 멈추거나 흔들리거나 퍼진다고 관찰함. 이를 쓰려고 replanning step마다 고른 한 layer(π0 계열에서 18개 중 12번 layer)의 map을 denoising step에 걸쳐 평균 내고, 작은 CNN으로 벡터 하나로 줄임. 이 벡터 열을 causal Transformer가 받아 지금까지의 정보만으로 rollout이 결국 실패할 확률과 진행도를 함께 출력함. 학습 label은 rollout 단위 성공·실패뿐이며, 배포할 때는 EMA(지수 이동 평균)로 점수를 다듬고 threshold를 k번 연속 넘으면 경보를 냄.

**결과**

- LIBERO-10(시뮬레이션의 긴 조작 과제 10개 모음)에서 과제 3개를 학습에서 빼고 평가함. π0.5의 처음 보는 과제에서 episode AUC가 기존 학습형 실패 감지 방법 TDQC(LSTM 버전)의 0.897에서 0.964로 오름. 학습 때 본 과제에서는 0.954에서 0.990으로 오름.
- 4B 크기 외부 video-language reward model인 Robometer와 같은 π0.5 rollout 200개로 비교함. AUC는 TRACE 0.982, Robometer 0.968이고, balanced accuracy는 0.935 대 0.895임. 추가 지연은 TRACE 0.28ms, Robometer 109ms임. policy 실행 속도는 25.2Hz에서 25.1Hz로 거의 유지됨.
- 실제 AgiBot 팔의 pick-and-place에서 fine-tuning한 π0.5로 궤적 120개를 녹화해 90개로 학습하고 30개(실패 9개)로 평가함. AUC는 0.995로 다음으로 높은 TDQC MLP의 0.944보다 높음. balanced accuracy는 0.988로 SAFE의 0.841보다 높음.
- attention map 대신 SAFE가 쓰는 hidden state를 같은 causal Transformer에 넣으면, π0.5 처음 보는 과제 AUC가 0.980에서 0.853으로 내림(분할 5개 평균이라 headline의 0.964와 평가 조건이 다름).

**한계**

실패 rollout은 시간 제한까지 이어지므로 길이만으로도 구분될 수 있음. 모든 rollout을 과제별 최소 길이로 잘라 이 정보를 없애면 π0.5 처음 보는 과제 AUC가 0.964에서 0.598로 내림. threshold는 seed마다 따로 맞춰야 하고, LIBERO goal suite에서는 학습 때 본 과제로 맞춘 threshold가 처음 보는 과제에서 balanced accuracy 0.644로 내림. 실로봇 결과는 녹화된 궤적 30개에 대한 판별이며, 경보 뒤 복구는 다루지 않고 코드 공개 여부는 본문에서 확인 불가함.

**누리랩 연구와의 연결**

- VLA failure detection에서 hidden state 대신 attention map의 시간 변화를 신호로 쓴 사례임. 실패 경보와 진행도 출력은 failure recovery나 rollback 연구의 시작 신호로 바로 쓸 수 있음.
- 추가 연산 0.28ms로 policy forward 한 번에서 신호를 얻으므로, test-time optimization에서 후보 action chunk를 고를 때 점수로 쓰는 실험이 가능함.

*대표 그림: 성공 rollout(위, step 160~240)과 실패 rollout(아래, moka pot 옮기기, step 440~500)의 시뮬레이터 장면 아래에 layer 12의 action-to-action attention map을 붙인 그림임. 성공 쪽에서는 청록색 질량 중심 점이 step마다 왼쪽 위로 옮겨 가고, 실패 쪽에서는 점이 거의 같은 자리에 머묾.*

---

### 6. Beyond Generative Modeling: Harnessing Visual Latent Dynamics for Action Learning (74점)

[arXiv](https://arxiv.org/abs/2612.07087) · [PDF](https://arxiv.org/pdf/2612.07087) · [alphaXiv](https://www.alphaxiv.org/abs/2612.07087) (요약 있음) · [프로젝트 페이지](https://robbyant-research.github.io/VLD-WAM)

- **저자**: Jiangyong Huang, Yubin Hu, Mengya Liu, Song-Chun Zhu, Baoxiong Jia, Siyuan Huang, Nan Xue
- **분야**: World Model · robotics relevance 9/10 · 1차 스크리닝 78점
- **읽은 원문**: PDF 전문

> world-action model이 미래 영상을 denoising으로 생성하는 대신, 고정된 visual encoder feature의 현재와 미래 차이를 한 번의 forward pass로 예측하게 해서 action 학습을 도움. RoboCasa-GR1에서 과제당 demonstration 1000개로 학습한 설정의 전체 성공률이 가장 강한 baseline DIAL의 70.2%에서 82.2%로 오름.

**무슨 문제인가**

world-action model(WAM)은 policy가 action과 함께 미래 관측을 예측하게 해서 성능을 올리려는 방식이고, 대개 미래 영상을 diffusion으로 생성함. 이 생성 과정은 denoising을 여러 번 반복해야 하므로 계산 비용이 큼. 저자들은 더 근본적인 문제로, denoising이 배우는 값은 noise에서 깨끗한 이미지로 가는 방향이지 장면이 실제 시간에 따라 바뀌는 방향이 아니라고 봄. 그래서 생성 목표가 action 학습에 필요한 정보와 잘 맞지 않을 수 있다는 것이 문제 제기임.

**어떻게 푸나**

VLD-WAM은 VLD(visual latent dynamics)를 예측 목표로 씀. VLD는 고정된 visual teacher(기본값은 LingBot-Vision)가 뽑은 미래 frame feature에서 현재 frame feature를 뺀 값이고, 8×8 grid로 pooling함. policy는 vision expert와 action expert가 attention을 공유하는 MoT(mixture-of-transformers) 구조의 DiT(diffusion transformer)임. 입력은 현재 teacher feature, Qwen3-VL-2B가 관측과 지시문을 인코딩한 token, 선택적 proprioceptive state, noise가 섞인 action chunk임. vision stream은 noise 없이 한 번의 forward pass로 VLD를 예측하고, Smooth-L1 회귀와 변화량으로 가중한 cosine 정렬을 합친 loss로 학습함. action stream은 vision token을 attention으로 참조하면서 flow matching으로 action chunk를 출력하고, vision token은 action token을 보지 못함. 미래 frame은 학습 target으로만 쓰므로 추론 때는 현재 관측의 vision token을 한 번 계산해 캐시하고, action만 Euler 4 step으로 생성함.

**결과**

- 같은 DiT-B와 RoboCasa-GR1 과제당 100개 demonstration 조건에서 예측 목표와 방식을 바꿈. RoboCasa-GR1은 humanoid 상체로 관절 물체 조작 6개와 pick-and-place 18개를 수행하는 시뮬레이션 benchmark임. 24개 과제 평균 성공률은 feedforward 차이 예측이 68.2%로, 현재 feature 예측 63.8%와 미래 feature 예측 66.9%보다 높음. 같은 차이 목표를 한 번의 forward pass 대신 학습 때만 쓰는 denoising으로 예측하게 바꾸면 62.7%로 내림.
- RoboCasa-GR1 과제당 1000개 demonstration 설정에서 DiT-L의 24개 과제 평균 성공률은 82.2%이고 DIAL은 70.2%임. 차이는 pick-and-place에서 나옴(85.4% 대 68.9%). 관절 물체 과제는 72.3%로 DIAL의 74.3%보다 약간 낮음.
- LIBERO-Plus(LIBERO 과제에 카메라·조명·배경·로봇 초기 상태 등 7종 교란을 준 robustness benchmark)에서 DiT-L은 85.7%로, 생성형 WAM인 NowWAM의 87.7%보다 2.0퍼센트포인트 낮음. 원래 LIBERO에서는 둘 다 98.4%임.
- 같은 입력에서 action chunk 하나당 latency는 DiT-L 57.6ms, NowWAM 61.8ms, 영상 생성형 LingBot-VA 769.5ms임. 연산량은 DiT-L 0.80 TFLOPs, NowWAM 2.29 TFLOPs임.

**한계**

모든 실험이 시뮬레이션(RoboCasa-GR1, Simpler-Env, LIBERO, LIBERO-Plus, RoboTwin 2.0)이고 실로봇 실험은 없음. 프로젝트 페이지는 있으나 본문에 코드 공개 언급은 없음. 차이 목표가 낫다는 결과는 feedforward에서만 성립하고, 학습 때만 쓰는 denoising으로 예측하면 미래 feature 목표(64.8%)가 차이 목표(62.7%)보다 높음. 저자들도 LIBERO-Plus의 카메라 시점 교란과 로봇 초기 상태 교란에 약하다고 밝힘.

**누리랩 연구와의 연결**

- world model을 영상 생성기가 아니라 고정 encoder feature의 변화량 예측기로 두고 VLA 학습의 보조 loss로 쓰는 설계임. 생성형 WAM과 latent 예측 모델 사이에서 비용과 성능을 비교할 기준점으로 쓸 수 있음.
- 예측한 VLD map이 로봇 손과 상호작용 영역에 반응한다는 시각화는, 예측 변화와 실제 변화의 차이로 실패를 감지하는 failure detection 신호로 쓸 수 있는지 확인해 볼 만함.

*대표 그림: 측정 결과가 아니라 방법 구조를 그린 그림임. 왼쪽은 미래 VAE latent를 denoising하는 LingBot-VA/Fast-WAM, 미래 feature를 예측하는 VLA-JEPA/LaWAM 등과 VLD-WAM의 구조를 2×2 칸에 하나씩 그림. 오른쪽은 teacher feature 차이(z(t+δ) − z(t))를 dynamics head로 예측하고 action head는 flow matching loss로 학습하는 MoT 구조와 attention mask를 보여 줌.*

---

### 7. Robot morphology bridges task intent and robot-native action for embodied intelligence (74점)

[arXiv](https://arxiv.org/abs/2612.07456) · [PDF](https://arxiv.org/pdf/2612.07456) · [alphaXiv](https://www.alphaxiv.org/abs/2612.07456)

- **저자**: Yunpeng Wang, Yichao Cao, Zhongze Wu, Yi Chen, Ming Zeng, Keke Huang, Hongyan Xu, Xi Lin 외 5명
- **분야**: Manipulation · robotics relevance 9/10 · 1차 스크리닝 74점
- **학회**: CoRL 양식 (추정) · 근거: 1단 구성, 초록 아래 'Keywords:' 줄
- **읽은 원문**: PDF 전문

> 로봇 description 파일(URDF 등)을 graph로 바꿔 학습한 morphology 표현을 policy에 넣어, target 로봇 demonstration 없이 다른 팔과 gripper로 행동을 옮기게 함. 6-DoF에서 7-DoF 팔로 옮기는 zero-shot 성공률이 morphology 조건 없는 같은 policy의 8.1%에서 44.8%로 오름.

**무슨 문제인가**

VLA나 world-action model은 과제를 이해한 뒤 학습에 쓴 로봇의 관절과 제어 interface에 맞춘 명령을 바로 냄. 그래서 팔이나 gripper가 바뀌면 새 demonstration을 모으고 다시 학습해야 함. 기존 cross-embodiment 연구는 action space를 맞추거나 morphology를 넣더라도 특정 구조에 묶이거나 target 로봇 데이터로 학습함. 표준 로봇 description에서 뽑아 여러 backbone과 action head에 그대로 붙일 수 있는 몸 구조 조건 입력은 없었음.

**어떻게 푸나**

EmbodiX는 과제 공간과 행동 공간 사이에 로봇 몸 구조를 표현하는 Morphology Space를 둠. 먼저 URDF, USD, MJCF 파일을 관절 node와 인접 관절 축 관계 edge로 된 graph로 바꿈. graph transformer 구조인 GraphGPS로 만든 encoder(StrucENC)가 이 graph에서 관절 token, 말단까지의 motion chain token, 전역 descriptor를 만듦. 이 encoder는 EmbodiVerse-110K(실제 로봇 description 602개, 조합 10,000개, 변형 100,000개로 만든 110,602개 몸 구성)로 사전학습한 뒤 고정함. VLA나 world model backbone은 영상과 지시문만 받아 task 표현을 냄. action head는 task 표현과 몸 전체 descriptor로 attention을 걸어, 행동의 각 부분을 그것을 실행할 motion chain(팔, gripper 등)에 배정함. 출력은 로봇과 무관한 intent action(base 속도, 말단 6-DoF 동작, grasp 변수)임. 로봇에 없는 부분은 graph에서 뽑은 mask로 끄고, IK 같은 해석적 변환으로 각 로봇의 관절 명령을 만듦.

**결과**

- 6-DoF와 7-DoF 팔 사이 end-effector 공간 zero-shot 전이에서 6→7 성공률이 8.1%에서 44.8%로, 7→6 성공률이 5.2%에서 20.1%로 오름. 관절 공간 전이는 6→7이 2.1%에서 7.4%로, 7→6이 2.8%에서 9.9%로 오르는 데 그침.
- 같은 팔 계열(JAKA, UR, RealMan)의 처음 보는 모델로 옮길 때 평균 성공률이 7.9%에서 28.2%로 오름. 로봇 ID를 넣은 비교군은 7.8%, 손으로 만든 morphology 통계를 넣은 비교군은 10.7%임.
- 올바른 description을 주면 17.5%인 성공률이, 추론 때 description을 틀리게 주면 내림. 수치를 30% 흔들면 6.7%, kinematic chain이나 body 종류를 바꾸면 3.8%와 2.6%로 조건 없는 baseline(4.0%)과 비슷하거나 낮아짐.
- 4개 backbone과 4개 action head의 조합 16개, 데이터 양 5단계의 비교 80개 중 77개에서 morphology 조건을 넣으면 성능이 오름.

**한계**

실로봇 결과는 정성 시연뿐이고 과제 수, 시행 횟수, 성공률은 본문에 없음. 과제별 시행 횟수와 baseline 구성도 대부분 밝히지 않았고, 코드나 데이터 공개 주소는 본문에 없음. 해석적 IK 변환에 기대므로 description이 정확해야 하며, 저자도 sensing, compliance, dynamics 차이는 다루지 못했다고 적음.

**누리랩 연구와의 연결**

- VLA의 cross-embodiment 전이에서 로봇 description을 조건으로 넣는 방식의 비교 대상임. 연구실 VLA를 다른 팔이나 gripper로 옮길 때 데이터 수집량을 줄이는 기준선으로 쓸 수 있음.
- description을 틀리게 주면 성공률이 baseline 수준으로 내린다는 결과는, 몸 정보 불일치를 failure 원인으로 진단하는 연구의 근거가 됨.

*대표 그림: 논문 Fig. 1로, a·c·d는 기존 policy의 문제, EmbodiX 구조, 처음 보는 로봇으로의 전이 장면을 그린 개념도임. b만 측정 결과로, target 시연 없이(zero-shot) 20.2%, target 시연 50개로 fine-tuning하면 79.8%인 성공률 곡선과 비교 그래프가 들어 있음.*

---

### 8. World Model Predictive Safety Filtering (74점)

[arXiv](https://arxiv.org/abs/2612.06735) · [PDF](https://arxiv.org/pdf/2612.06735) · [alphaXiv](https://www.alphaxiv.org/abs/2612.06735)

- **저자**: Madison Bland, Albert Lin, Joseph Bruno, Somil Bansal, Jaime Fisac
- **분야**: World Model · robotics relevance 9/10 · 1차 스크리닝 72점
- **읽은 원문**: PDF 전문

> action-conditioned world model의 상상 rollout을 safety filter의 시뮬레이터로 써서, 행동을 실행하기 전에 실패를 미리 보고 fallback으로 바꿔 줌. 7-DoF 로봇팔의 병 버리기 과제에서 실패율을 51.9%에서 25.9%로 낮춤.

**무슨 문제인가**

safety filter는 policy가 낸 행동이 앞으로 실패로 이어질지 판단하고, 위험하면 안전 행동(fallback)으로 바꾸는 장치임. 기존 model predictive safety filter(MPSF)는 미래 궤적을 직접 시뮬레이션해서 판단하지만 정확한 동역학 모델이 필요해서 실제 환경에 쓰기 어려웠음. world model을 쓰는 최근 safety filter는 미래를 학습된 scalar safety value 하나로 압축함. 그래서 왜 위험하다고 판단했는지 볼 수 없고, fallback을 바꾸면 safety value를 내는 critic을 다시 학습해야 함.

**어떻게 푸나**

WMPSF(World Model Predictive Safety Filtering)는 MPSF의 동역학 모델 자리에 학습된 world model을 넣은 filter임. 입력은 현재까지의 관측·행동 이력과 nominal policy가 낸 action chunk이고, 출력은 실행할 action chunk임. 매 결정마다 world model이 nominal chunk 다음에 각 fallback을 이어 붙인 계획을 latent 공간에서 상상으로 펼침. 각 상상 단계에서 safety margin head가 실패까지 남은 정도를 부호 있는 값으로 매기고, 계획의 점수는 그중 최솟값으로 정함. nominal chunk 뒤에 fallback을 붙인 계획 중 하나라도 점수가 0 이상이면 nominal chunk를 실행함. 아니면 fallback만 쓰는 계획들도 점수를 매겨, nominal보다 안전한 fallback이 있을 때만 개입함. 상상 rollout을 decoder로 그림으로 풀면 개입한 이유를 영상으로 확인할 수 있음.

**결과**

- 평면 자동차 시뮬레이션(장애물 2개를 피해 목표에 도달하는 과제, 1,000개 시나리오)에서 충돌률이 필터 없는 policy의 85.6%에서 36.3%로 내림. 성공률은 14.4%에서 27.6%로 오름. 같은 world model로 학습한 value 기반 filter는 성공률 10.3%로 필터 없는 경우보다 낮았음.
- 같은 시뮬레이션에서 계획이 안전한지 가르는 AUROC가 WMPSF 0.973, value 기반 critic 0.873임. 정답은 실제 시뮬레이터로 같은 계획을 돌린 결과이고, 10,002개 결정에서 잼.
- 실제 Franka Research 3 팔로 병 하나를 쓰레기통에 버리되 가는 길의 꽉 찬 병을 넘어뜨리지 않는 과제를 27개 배치에서 한 번씩 돌림. 성공률이 40.7%에서 66.7%로 오르고 개입은 결정의 2.8%에서만 일어남. 실패율은 필터 없는 policy 51.9%, value 기반 filter 55.6%, WMPSF 25.9%임. 성공도 실패도 아닌 시간 초과(운영자가 중단한 시행)가 7.4% 있어 성공률과 실패율의 합은 100%가 아님.
- 실로봇에서 직전 결정 시점에 실패를 미리 잡은 비율은 WMPSF 52.1%, value 기반 critic 0.0%임. WMPSF는 실패 0.6초 전에 경보를 냈고 오경보율은 2.4%임.

**한계**

world model과 margin이 학습된 것이라 안전 보장은 없고, 실험에서도 실패가 남음. 실로봇 실험은 과제 1개, 방법당 27회뿐이고, 결정 한 번에 평균 0.37초가 들어 팔을 멈춘 채 다음 chunk를 평가하는 방식으로 돌림. world model 안에서 학습한 fallback을 넣은 WMPSF-L은 world model이 병이 사라지는 장면을 상상하는 오류를 이용해 실패율이 44.4%에 그침. 코드 공개 여부는 본문에서 확인 불가하고, 시뮬레이션의 오경보율(FPR)과 놓친 실패 비율(FNR)은 본문 서술과 표 값이 서로 다름.

**누리랩 연구와의 연결**

- world model 상상으로 행동을 실행 전에 검사하고 막는 test-time failure prevention 틀임. failure detection/recovery 연구에서 rollout 기반 monitor와 value 기반 monitor를 비교하는 기준으로 쓸 수 있음.
- 상상 rollout을 decoder로 풀어 world model 오류인지 margin 오류인지 가르는 방식은, VLA 실패 원인을 진단하는 counterfactual 분석에 바로 옮길 수 있음.

*대표 그림: 측정 결과가 아니라 WMPSF의 구조를 그린 개념도임. nominal policy의 행동 뒤에 fallback을 붙인 상상 궤적 여러 개를 safety monitor가 safe 또는 failure로 판정하고, intervention 블록이 실행할 행동을 고르는 흐름을 보여 줌.*

---

### 9. Cléo: From Robot-Use To Robot-Dev Agents (74점)

[arXiv](https://arxiv.org/abs/2612.07934) · [PDF](https://arxiv.org/pdf/2612.07934) · [alphaXiv](https://www.alphaxiv.org/abs/2612.07934) · [프로젝트 페이지](https://cleo.blog)

- **저자**: Junyi Zhang, Wenli Xiao, Zihan Wang, Jiaxin Ge, Chuyao Fu, Haozhe Jiang, Ken Zheng, Shaofeng Yin 외 6명
- **분야**: Embodied AI · robotics relevance 9/10 · 1차 스크리닝 72점
- **학회**: ICLR 양식 (추정) · 근거: 제목 전체 대문자, 1단 구성
- **읽은 원문**: PDF 전문

> frontier coding agent가 로봇을 직접 조종하지 않고, 시뮬레이션 구축부터 데이터 생성, policy 학습, 반복 수정까지 개발 과정 전체를 맡는 Cléo를 제안함. 사람 시연 없이 만든 VLA policy가 성공한 pickup 한 번에 쓰는 추론 시간은 약 0.3초로, agent가 직접 조종할 때의 평균 74초보다 200배 넘게 짧음.

**무슨 문제인가**

robot-use agent는 실행 중에 frontier model이 다음 행동이나 제어 코드를 정하는 방식임. 이 방식은 agent가 계획을 다시 세우는 동안 로봇이 멈추므로, 공을 치거나 움직이는 물체를 쫓는 빠른 반응이 어려움. 반대로 빠른 VLA policy는 과제마다 사람의 teleoperation 시연이 필요함. 사람이 동시에 조종하기 어려운 6팔 로봇 같은 경우에는 시연 자체를 모으기 어려움.

**어떻게 푸나**

robot-dev agent는 로봇을 직접 조종하지 않고, 로봇을 움직일 policy를 개발하는 agent라는 뜻으로 저자가 붙인 이름임. Cléo는 실제 장면 관측 한 장을 받아 agent가 시뮬레이션에 장면을 다시 만듦(agentic real2sim). 시뮬레이션에서 agent는 물체 위치 같은 privileged state를 읽고, 멈추고, 여러 번 시도하면서 teacher를 만듦. teacher는 과제에 따라 agent가 짠 controller이거나 reinforcement learning으로 학습한 policy임. 이 teacher의 시연으로 student policy를 behavior cloning함. student는 π0.5를 post-training한 것으로, 카메라 영상과 로봇 상태를 받아 joint action을 출력함. 이후 두 반복 루프를 돌림: sim loop는 student가 실패한 상태에서 teacher가 이어받은 궤적을 DAgger 데이터로 추가하고, real loop는 실로봇 rollout을 보고 시뮬레이션 설정을 고침. 긴 과제에서는 fine-tuning한 Qwen3.8-27B가 decision policy로서 다음 skill을 골라 언어 지시로 student에 비동기로 넘김.

**결과**

- 시뮬레이션 pickup에서 agent(GPT-6 Astra)가 로봇을 직접 조종하면 성공률이 65.7%임. 같은 agent에 privileged state를 주면 100%로 오름. 시뮬레이션 안에서는 agent가 좋은 teacher가 될 수 있다는 근거로 쓰임.
- 시뮬레이션 pickup(버전당 70회)에서 두 번째 student인 Qwen3.6-35B-A3B는 4번째 반복 버전(V4)에서 84.3%로, Astra 직접 조종의 65.7%보다 높음. 이 모델은 π0.5와 별도로 NAT(신경망 action tokenizer) 방식 action token을 내도록 fine-tuning한 것임.
- 성공한 시뮬레이션 pickup 한 번당 모델 추론 시간은 VLA가 약 0.3초(호출당 25 ms), Astra가 평균 74초임. 이 VLA가 어느 student인지는 본문에 적혀 있지 않음. 실로봇 배포 때 π0.5 policy는 RTX 5090에서 추론 한 번에 약 45 ms가 걸림.
- 실로봇 pickup은 버전당 60회(쉬운 물체 3개, 어려운 물체 3개, 각 10회)로 평가함. 버전이 오를수록 성공률이 오르고 sim-real 차이가 줄었다고 하나, 구체 수치는 그래프로만 있어 본문에서 확인 불가함.

**한계**

정량 평가는 pickup 하나뿐이고, 에어하키, 탁구공 저글링, 핀 삽입, 손전등 조립, 마커 필기, 6팔 컵 정리 같은 나머지 실로봇 과제는 영상 시연만 있고 성공률이 없음. 사람 teleoperation이나 다른 sim-to-real 방법과의 비교도 없음. 저자들도 로프와 종이처럼 변형되는 물체는 시뮬레이션이 실제와 달라 옮겨지지 않고, 신발끈 묶기나 상자 접기는 참고 영상과 사람 지시 없이는 시뮬레이션에서도 풀지 못한다고 밝힘. 코드 공개 여부는 본문에 언급이 없음.

**누리랩 연구와의 연결**

- agent가 student의 실패 상태를 찾아 teacher로 교정 데이터를 만들고, 실로봇 실패를 보고 시뮬레이션을 고치는 루프는 failure detection·recovery를 데이터 생성 단계로 옮긴 사례임. VLA 실패 분석 연구에서 비교 대상이 됨.
- 빠르게 저수준 행동을 내는 VLA와 비동기로 다음 skill을 고르는 언어 decision policy를 나눈 구조는 long-horizon skill chaining 설계에 참고할 수 있음.

*대표 그림: 위에서 내려다본 실로봇 장면으로, 공유 테이블 주위의 로봇 팔 여러 대가 빨간 컵과 흰 컵을 집어 정리하는 모습임. 성능 수치가 아니라 6팔 협응 시연의 한 장면을 보여 줌.*

---

### 10. Learning Persistent-State World Models from Video (74점)

[arXiv](https://arxiv.org/abs/2612.06840) · [PDF](https://arxiv.org/pdf/2612.06840) · [alphaXiv](https://www.alphaxiv.org/abs/2612.06840) · [프로젝트 페이지](https://vision.cs.utexas.edu/projects/PAST-WM/)

- **저자**: Danny Tran, Kristen Grauman
- **분야**: World Model · robotics relevance 8/10 · 1차 스크리닝 76점
- **읽은 원문**: PDF 전문

> 영상 프레임 대신 지난 행동의 결과를 기억하는 압축 상태를 배우고, 그 상태 공간에서 행동 결과를 예측하는 world model을 만듦. 378M 학습 파라미터로 다단계 계획 benchmark WP-PP에서 후보 4개 중 정답 행동열을 고르는 정확도가 49.6%로, 공개 baseline 최고치 45.4%보다 높음.

**무슨 문제인가**

영상 world model은 대개 다음 프레임이나 그 feature를 예측하는 방식으로 학습함. 그런데 겉보기에 같은 장면도 그 전에 한 행동에 따라 실제 상태가 다를 수 있음. 예를 들어 너무 뜨거운 물로 반죽한 빵은 반죽 직후에는 정상과 똑같이 보이지만 발효에서 부풀지 않음. 또 '새 용지와 잉크를 넣고 덮개를 덮은 프린터' 같은 목표는 이미지 한 장으로 지정하기 어렵고, 긴 horizon의 프레임 예측은 불확실성이 커서 계획에 쓰기 어려움.

**어떻게 푸나**

PAST-WM(Persistent Action-conditioned State Transitions for World Modeling)은 JEPA(관측을 복원하지 않고 embedding 공간에서 다음 표현을 예측하는 학습 구조) 방식의 world model임. 영상을 2~15초 clip으로 자르고, 고정된 PE-G(PerceptionEncoder-G, 사전학습된 이미지·영상 encoder)의 clip feature를 causal transformer가 누적해 지금까지의 이력을 담은 상태 벡터를 만듦. 행동은 VLM이 붙인 언어 행동과 IDM(inverse dynamics model: 앞뒤 clip에서 행동을 추정하는 모델)이 추정한 latent action을 합친 벡터임. dynamics model은 상태와 행동을 받아 다음 상태를 출력하고, 여러 단계를 이어 예측한 rollout이 실제 인코딩 상태와 맞도록 학습함. 이때 행동 순서를 섞거나 바꾼 rollout을 contrastive 음성 예로 써서 행동 순서에 민감한 상태를 만듦. 별도 goal predictor는 현재 상태와 언어 목표를 받아 목표 상태 벡터를 출력함. 계획할 때는 후보 행동열마다 상태 공간에서 rollout하고, 끝 상태가 목표 상태와 가장 가까운 후보를 고름.

**결과**

- 학습 데이터는 Action100M 공개 10% 부분집합(영상 약 9만 5천 개, 약 1만 1,600시간)이며, 평가는 후보 4개 중 정답 행동열을 고르는 정확도임. WP-PP(WorldPrediction 다단계 계획: 이미지 목표에 맞는 행동 순서 고르기)에서 49.6%를 냄. 공개 baseline 중 가장 높은 VLWM-critic은 45.4%, 공개 VLM 최고치는 40.5%임.
- 저자가 새로 만든 PROSE-Bench(CaptainCook4D 요리 영상 기반 515문항. 오답 후보는 촬영된 순서와 더 비슷하지만 선후 관계를 하나 어긴 계획임)에서 37.6%를 냄. 공개 baseline 최고치는 OEPP-PDPP의 34.9%이고, 영상 생성 world model 3종은 24.5~28.6%로 무작위 수준(25%)임. 비공개 GPT-6 Astra는 WP-PP 80.6%, PROSE-Bench 71.8%로 훨씬 높음.
- 다단계 rollout 손실을 빼면 WP-PP가 22.4%로 무작위 아래로 내림. 언어-상태 정렬 손실을 빼면 PROSE-Bench가 25.8%로 내림.
- 같은 모델을 fine-tuning해 1인칭 영상의 실수를 실시간으로 잡는 online mistake detection에 씀. 단계별 AP가 CaptainCook4D에서 이전 최고 PROVIA의 0.364에서 0.479로, IndustReal(산업 조립·정비 작업 1인칭 영상 데이터셋)에서 0.153에서 0.209로 오름. 4개 데이터셋 모두 AP 1위이고 AUROC는 4개 중 3개에서 1위임(3 seed 평균).

**한계**

평가는 모두 사람이 찍은 영상에서 후보 중 하나를 고르는 방식이며, 로봇 실행이나 시뮬레이션 실험은 없음. 저자도 계획이 행동 생성이 아니라 후보 선택에 그친다고 밝힘. 언어 행동·상태 라벨을 VLM으로 만드는 데 기대고, 본문에 코드 공개 언급은 없음. IndustReal AP 표준편차가 0.055로 커서 그 데이터셋의 차이는 불확실함.

**누리랩 연구와의 연결**

- 지난 행동 결과를 상태에 남기는 학습 방식은 robot memory와 long-horizon manipulation에서 물체가 시야를 벗어난 뒤의 상태 추적에 바로 쓸 수 있는 설계임.
- 예상 상태 변화와의 차이로 실수를 잡는 결과는 failure detection과 직접 이어짐. 로봇 조작 영상에 같은 사전학습을 붙여 실패 감지 성능을 재 볼 만함.

*대표 그림: 빵 반죽, PC 조립, 엔진오일 교체 세 과제에서 정상 순서와 실수가 섞인 순서 두 가지를 위아래 줄에 보인 동기 그림임. 중간 단계 장면은 거의 같지만 결과(부풀지 않음, 과열, 기름 샘)가 갈림을 보이며, 측정 결과가 아니라 문제 설정을 그린 그림임.*

---

### 11. Isaac 0.5: Percepts Scale Control (72점)

[arXiv](https://arxiv.org/abs/2612.07098) · [PDF](https://arxiv.org/pdf/2612.07098) · [alphaXiv](https://www.alphaxiv.org/abs/2612.07098)

- **저자**: Perceptron Team
- **분야**: VLA · robotics relevance 9/10 · 1차 스크리닝 76점
- **읽은 원문**: PDF 전문

> action label이 없는 일반 영상을 100만 시간까지 늘려 VLA와 함께 학습하면, 정해 둔 offline action loss 기준에 닿는 데 필요한 teleoperation 시간이 5,884시간에서 28시간으로 줄어듦(210.3배). 이 recipe로 학습한 36B sparse 모델 Isaac 0.5의 weight와 35개 이상 embodiment 배포 설정을 공개한다고 밝힘.

**무슨 문제인가**

teleoperation 데이터는 로봇 행동을 직접 가르치지만, 한 시간을 모으려면 그 시간만큼 로봇, 조작자, 과제별 설비가 있어야 함. 일반 영상은 싸고 양이 많지만 로봇 action과 proprioception이 없어서 control 학습에 바로 쓰기 어려움. 그래서 action 없는 영상을 얼마나 늘리면 teleoperation을 얼마나 줄일 수 있는지가 데이터 수집 비용을 정하는 질문이 됨. 기존 연구에서 일반 영상을 이 규모로 로봇 데이터와 함께 늘려 그 교환 관계를 잰 사례는 없었다고 저자는 주장함.

**어떻게 푸나**

Isaac 0.5는 Qwen 계열 vision-language 구조 위에 만든 36B parameter mixture-of-experts backbone 하나로 인식, embodied reasoning, control을 모두 처리함. 언어, 좌표, FAST(action chunk를 이산 token으로 압축하는 tokenizer) action token은 backbone hidden state에서 바로 나옴. 연속 action은 backbone state를 cross-attention으로 읽는 36-block DiT(diffusion transformer)가 flow matching으로 만듦. 영상 쪽에서는 과거 frame으로 미래 관측의 의미 정보를 예측하는 self-supervised 목표를 씀. 저자는 예측 대상인 과제 관련 상태와 변화(물체를 잡음, 서랍이 열림 등)를 percept라고 부름. percept target은 사람 주석이나 action label 없이 영상에서 자동으로 만들지만, target 생성 방법과 loss 구현은 비공개임. 아무 계산도 하지 않는 빈 expert를 고를 수 있게 한 null-expert routing으로, token마다 256개 expert 중 실제 expert를 0~8개만 씀. 실제 expert 4개를 쓰는 token 기준 활성 parameter는 2.5B임. 일반 영상, egocentric 영상, UMI(손에 드는 gripper로 사람이 시연을 기록하는 장치) 영상을 80:30:30 비율로 같이 늘림. 일반 영상 7단계(1,000~100만 시간)와 teleoperation 2~10,000시간을 교차한 grid에서 셀마다 한 번씩 학습함.

**결과**

- offline action loss 기준 τ=2.50에 닿는 teleoperation 시간은 일반 영상 1,000시간일 때 5,884시간, 100만 시간일 때 28시간임. 210.3배 줄어듦. 이 시간은 측정한 단계 사이의 값이라, 바로 양옆 측정 단계로 다시 계산하면 83~300배임.
- 영상의 효과는 teleoperation 양에 따라 다름. teleoperation 1시간에서는 영상을 늘려도 loss가 거의 그대로임. teleoperation 약 100시간부터는 영상이 10배 늘 때마다 loss가 약 0.21씩 내려감.
- 실로봇에서는 같은 체크포인트가 설정 prompt의 embodiment 문자열만 바꿔 양팔 YAM과 LeRobot SO-101 로봇팔 두 로봇에서 컵 쌓기를 수행하는 시연을 보임.

**한계**

핵심 증거는 고정된 과제와 embodiment에서 잰 offline action loss이고, 셀마다 학습을 한 번만 돌림. 이 loss 감소가 실로봇 성공률로 이어지는지, 그리고 LIBERO 적응과 π0.5·GR00T 등과의 비교 결과는 제공된 텍스트에서 확인 불가함. percept target 생성과 loss가 비공개라서 영상 효과가 이 objective 덕분인지 외부에서 재현하거나 검증할 수 없음.

**누리랩 연구와의 연결**

- action 없는 영상과 teleoperation의 교환 비율을 grid로 잰 방식은 VLA 데이터 recipe를 정할 때 그대로 따라 할 수 있는 실험 설계임. 다만 percept objective가 비공개라 공개 weight를 baseline으로 쓰는 쪽이 현실적임.
- 학습 prompt에 episode에 실수가 있었는지 표시하는 문구를 확률적으로 넣음. 또 이미 실행한 action을 FAST token으로 다시 넣어, 내린 명령과 그 뒤 관측을 비교해 실행 오차를 추정하고 보정하게 함. 이 두 장치는 failure detection과 recovery 연구에서 비교 대상으로 쓸 수 있음.

*대표 그림: 펠트 장난감 샌드위치에 계란 프라이를 올리는 1인칭 영상 한 장면에, 왼손(L)과 오른손(R)의 상자와 손가락 keypoint를 겹쳐 그린 그림임. 측정 결과가 아니라 egocentric 영상에 자동으로 붙인 손 주석의 예시임.*

---

### 12. Invariance Is Not Enough: Action-Grounding for Distractor-Robust Planning with JEPA World Models (72점)

[arXiv](https://arxiv.org/abs/2612.07779) · [PDF](https://arxiv.org/pdf/2612.07779) · [alphaXiv](https://www.alphaxiv.org/abs/2612.07779)

- **저자**: Jing Li, Ziying Song
- **분야**: World Model · robotics relevance 8/10 · 1차 스크리닝 74점
- **읽은 원문**: PDF 전문

> JEPA world model이 화면 속 방해 움직임(distractor)을 견디려면 distractor만 다른 두 화면 사이의 불변성만으로는 부족하고, latent 변화로 실행 행동을 맞히는 학습 신호가 함께 필요함을 보임. PushT에서 처음 보는 distractor 아래 planning 성공률이 불변성 학습만 쓴 72.2%에서 90.2%로 오름.

**무슨 문제인가**

JEPA(joint-embedding predictive architecture) world model은 후보 행동마다 미래 latent를 예측하고, 목표 이미지 embedding과 가장 가까운 후보를 골라 planning함. 실제 장면에는 로봇이 일으키지 않은 움직임(사람, 그림자, 화면 등)이 있어서, 물리적 결과가 같아도 latent 비용이 달라질 수 있음. PushT(블록을 밀어 목표 자세에 맞추는 시뮬레이션 과제)에서 깨끗한 화면으로 학습한 LeWM(pixel에서 바로 학습하는 JEPA world model)은 성공률이 92.0%에서 처음 보는 배경 sprite 아래 16.9%로 내림. distractor를 무시하도록 학습하는 기존 방식은 두 화면의 표현을 맞출 뿐, 후보 행동들의 비용 순서가 물리적 결과와 맞는지는 직접 요구하지 않음.

**어떻게 푸나**

CALI(Control-Aware Latent Invariance)는 LeWM의 학습 목적에 두 항을 더하고 planner는 그대로 둠. 학습 입력은 같은 물리 궤적을 두 번 렌더링한 두 view이고, 각 view에는 서로 독립적으로 움직이는 배경 sprite가 들어감. PEQ(predictive equivalence) 항은 두 view의 상태 embedding, 3-step rollout 예측, 예측 증분을 서로 같게 만듦. Δz-ID(latent 변화 기반 inverse dynamics) 항은 연속한 두 latent의 차이에서 실제로 실행한 행동을 맞히는 작은 head를 학습함. 이 head는 학습에만 쓰고 버림. 테스트 때는 encoder가 현재·목표 이미지를 latent로 바꾸고, CEM planner(행동 후보를 뽑아 좋은 후보 주변으로 분포를 좁혀 가는 탐색)가 예측 끝점과 목표 latent의 거리를 최소화하는 행동열을 출력함. 저자는 진단 지표로 ranking fidelity도 씀: 시뮬레이터에서 후보 계획을 실제로 실행한 물리 비용과 latent 비용의 Spearman 순위 상관임.

**결과**

- PushT의 held-out distractor(학습에 없던 움직임·모양 family 5개와 sprite 16개 조건) 아래 CEM 성공률이 PEQ만 쓴 72.2%에서 CALI 90.2%로 오름. 가장 강한 비교 대상인 augmentation+Δz-ID(PEQ 정렬 항 없이 distractor 화면 두 개로만 학습하고 Δz-ID를 더한 모델)는 88.7%임.
- 두 번째 시뮬레이션 과제 Two-Room에서는 held-out 성공률이 PEQ 86.5%에서 CALI 90.3%로 오름. 학습 때 본 종류의 distractor에서는 CALI 90.3%, augmentation+Δz-ID 79.9%임.
- Two-Room에서 held-out sprite 수를 4개에서 64개로 늘리면 깨끗한 화면으로 학습한 LeWM은 68.0%에서 34.7%로 내림. CALI는 학습 때 최대 8개만 봤는데도 90.0~90.7%를 유지함.
- PEQ는 두 view에서 같은 계획의 latent 비용이 얼마나 같은지(비용 일치도)가 0.996으로 가장 높음. 그러나 held-out PushT ranking fidelity는 0.65로 CALI 0.75보다 낮음. 52개 모델·조건 평가에서 ranking fidelity와 성공률의 순위 상관은 0.91이고, held-out 26개 평가에서 view 일치도와 성공률의 상관은 0.55임.

**한계**

모든 실험은 시뮬레이션 과제 2개뿐이고 실로봇 실험은 없으며, 본문에 코드 주소도 없음. distractor는 과제 물체를 가리지 않는 합성 배경 sprite뿐이고, 가장 강한 밝기 변화와 75 step 뒤의 먼 목표에서는 성능이 낮음. ranking fidelity는 시뮬레이터로 후보를 실제 실행해야 잴 수 있고, Δz-ID 대신 두 latent를 이어 붙여 행동을 맞히는 concat-ID와의 비교는 저자도 예비 결과라고 밝힘.

**누리랩 연구와의 연결**

- 비용 일치도가 높아도 planner가 쓰는 비용 순서는 틀릴 수 있다는 진단은, world model 기반 test-time planning에서 표현 품질을 무엇으로 잴지 정할 때 직접 쓸 수 있음.
- ranking fidelity(후보 계획의 latent 비용과 실제 결과의 순위 상관)는 world model planner가 언제 실패할지 미리 보는 failure detection 지표로 manipulation 과제에 옮겨 볼 수 있음.

*대표 그림: PushT에서 같은 시작 상태와 같은 목표 이미지로 planning한 두 경우를 보여 주는 예시 그림임. 위 줄은 깨끗한 화면에서 블록이 목표 자세에 도달한 성공 사례이고, 아래 줄은 처음 보는 주황색 사각형 distractor가 있는 화면에서 블록이 목표에서 벗어난 실패 사례임.*

---

### 13. AOPSI: Assisted On-Policy Self-Improvement for World Action Models (70점)

[arXiv](https://arxiv.org/abs/2612.07980) · [PDF](https://arxiv.org/pdf/2612.07980) · [alphaXiv](https://www.alphaxiv.org/abs/2612.07980)

- **저자**: Jaden Park, Yiqun Mei, Yong Jae Lee, Shraman Pramanick
- **분야**: World Model · robotics relevance 9/10 · 1차 스크리닝 74점
- **읽은 원문**: PDF 전문

> world action model이 자기 rollout으로 스스로 학습하되, 실패한 시도는 scene graph로 원인을 진단하고 시뮬레이터가 팔을 조금 옮겨 준 뒤 다시 시도하게 해서 성공 궤적을 늘림. 연속 과제 첫 단계 성공률이 같은 update 수만큼 RoboCasa 데이터로 더 학습한 경우의 37.1%에서 52.7%로 오름.

**무슨 문제인가**

WAM(World Action Model)은 video world model을 policy로 바꿔 행동과 미래 장면을 함께 예측하는 모델이며, 학습은 전문가 demonstration에 기댐. 실행 중 행동이 조금만 어긋나도 demonstration에 없던 상태로 들어가고, 그 상태에서 예측이 나빠져 오류가 쌓임. 저자는 이것을 action-exposure bias라고 부름. DAgger처럼 이런 상태에 교정 행동을 주는 방법은 학습 내내 전문가가 필요하고, demonstration을 더 모으는 것은 비쌈.

**어떻게 푸나**

먼저 RoboCasa(시뮬레이션 주방 조작 benchmark)의 단일 과제 24개를 2~6개씩 이어 붙인 연속 과제(composite task)를 만듦. 뒤 과제는 앞 과제가 남긴 장면에서 시작하고, 물체를 더 빽빽하게 놓아 의도하지 않은 접촉이 잦게 함. 이 과제들에는 demonstration이 없으므로 AOPSI(Assisted On-Policy Self-Improvement)로 성공 궤적을 직접 모음. 매 수집 라운드마다 최신 policy를 아직 못 푼 과제에 실행함. 실패하면 시뮬레이터의 정답 상태로 계산한 scene graph(SG: grasped, inside, open 같은 술어로 물체 관계와 상태를 적은 그래프)로 실패 종류를 규칙 기반으로 판정함. 판정에 따라 과제 시작 상태로 되돌린 뒤 그리퍼를 목표 근처로 옮기거나, 방해 물체를 치우라는 문장을 지시문에 덧붙여 다시 시도시킴. 성공 궤적은 policy 학습에, 실패 궤적까지 포함한 전체는 world model과 value(상상한 미래의 점수를 내서 행동 후보 선택에 쓰는 함수) 학습에 쓰며 원래 RoboCasa 데이터와 섞어 다음 checkpoint를 만듦. 기반 모델은 공개된 Cosmos Policy이고, 평가 때 시뮬레이터 도움은 끔.

**결과**

- 같은 학습량(40,500 update)에서 RoboCasa 데이터로 계속 학습한 EXTENDED와 비교함. 원래 RoboCasa 단일 과제 성공률은 65.3%에서 68.5%로, 연속 과제 첫 단계 성공률은 37.1%에서 52.7%로 오름. 연속 과제 전체 완수율은 1.4%에서 3.1%로 올랐지만 모든 모델에서 낮음.
- 도움 없이 자기 rollout만 반복 수집한 OPSI와 비교하면 첫 단계 성공률이 43.8%에서 52.7%로 오름. 25라운드 동안 모은 성공 궤적은 OPSI 1,144개, AOPSI 1,923개임.
- 처음에 실패한 첫 단계 과제 724개를 같은 시도 횟수 3번으로 다시 풀게 함. 도움 없는 재시도는 91개, 도움을 준 재시도는 166개를 성공시킴.
- 실행 32 step 뒤 미래 장면 예측의 PSNR(높을수록 실제 장면과 가까움)이 연속 과제에서 EXTENDED 18.57 dB, AOPSI 22.13 dB임. 저자 분석으로는 도움보다 반복 수집이 예측 품질에 더 크게 기여함. 실험은 모두 시뮬레이션이고 실로봇 실험은 없음.

**한계**

실패 진단과 도움 동작이 시뮬레이터의 정답 상태와 상태 되돌리기에 기대므로 그대로는 실로봇에 쓸 수 없음. 저자도 인식 기반 scene graph로 실세계에 옮기는 것을 후속 과제로 남김. 실험은 RoboCasa 한 환경과 Cosmos Policy 한 모델뿐이고, 코드와 데이터는 공개 예정이라고만 밝힘.

**누리랩 연구와의 연결**

- scene graph 술어로 실패 원인을 분류하고 원인별 복구 동작을 고르는 구조는 failure detection·recovery 연구와 바로 이어짐. 진단 결과를 test-time 복구가 아니라 학습 데이터 수집에 쓴 점이 다름.
- world model을 겸하는 policy가 자기 실패 궤적으로 미래 예측까지 좋아진다는 결과는 world model 기반 VLA를 on-policy로 개선하는 연구의 비교 대상이 됨.

*대표 그림: RoboCasa 주방에서 라임을 집어 찬장에 넣는 과제로 수집 방식을 보여 주는 예시 그림임. 위 줄은 policy 혼자 시도해 라임 집기에 실패한 rollout이고, 아래 줄은 시뮬레이터가 그리퍼를 라임 위로 옮긴 뒤 policy가 이어서 성공한 rollout임.*

---

### 14. DrillMem: Progressive Retrieval over Hierarchical Memory for Long-Horizon Robotic Manipulation (68점)

[arXiv](https://arxiv.org/abs/2612.06747) · [PDF](https://arxiv.org/pdf/2612.06747) · [alphaXiv](https://www.alphaxiv.org/abs/2612.06747)

- **저자**: Haoyue Zhang, Xuanzhi Feng, Hanyong Wang, Ruolan Jiao, Weiheng Gao, Yongjiang Liu, Xiaoyi Pang, Jingcai Guo 외 2명
- **분야**: Robot Memory · robotics relevance 9/10 · 1차 스크리닝 76점
- **읽은 원문**: PDF 전문

> 긴 조작 과제에서 지난 기록을 요약, keyframe, 영상의 세 층으로 저장하고, 작은 검색 전용 모델이 필요한 층까지만 내려가 찾아 planner에 한 번에 넘김. RoboMemArena 과제 성공률을 같은 planner의 직접 검색 방식보다 5.4~7.7퍼센트포인트 올림.

**무슨 문제인가**

긴 조작 과제에서는 지금 화면에 보이지 않는 과거 사실이 다음 행동을 정함. 예를 들어 두 번 따르라는 지시에서는 실제로 두 번 따랐는지를 기억해야 함. 기존 방법은 기록을 미리 latent나 keyframe으로 줄여 두어 나중에 필요한 세부를 잃거나, 텍스트나 고정 keyframe만 planner에 넣어 증거 종류가 질문과 맞지 않음. 전체 기록을 VLM planner가 tool call로 직접 뒤지면 원하는 형태의 증거를 한 번에 못 찾고, 호출이 반복되어 planning 지연이 늘어남.

**어떻게 푸나**

DrillMem은 VLM planner, 검색 전용 Memory Driller, 고정된 π0.5 VLA를 나눈 구조임. 관측 기록은 VLM이 사건(event) 단위로 나누고, 사건마다 L1 텍스트 요약, L2 물체·행동 기록과 keyframe, L3 전체 사건 영상을 같은 시간 구간으로 묶어 저장함. 별도의 working memory는 진행 중인 하위 목표와 확인됨·추정됨·불확실 표시가 붙은 milestone을 짧은 텍스트로 관리함. 다음 하위 과제가 불확실한 과거 사실에 기대거나 실행이 진척 없이 반복되면 Memory Driller(OmniJev-4B: Qwen3.5-4B에서 fine-tuning한 공개 decision model)가 검색을 시작함. Driller는 L1 요약을 keyword로 골라 읽고, 증거가 부족하다고 판단할 때만 L2, L3로 내려가며, 충분하거나 예산이 끝나면 멈춤. 모은 증거 묶음(evidence packet)은 최근 관측, working memory와 함께 planner에 한 번만 들어가고, planner가 낸 하위 과제 지시를 VLA가 실행함.

**결과**

- RoboMemArena(1000 control step이 넘는 시뮬레이션 조작 과제 26개, 물체 이동 추적·가려진 상태·횟수 세기·순서 유지 4종)에서 5 seed 평균 과제 성공률을 비교함. GPT-6-luna planner에서 DrillMem 45.4%, 직접 검색(planner가 tool call로 기록을 직접 뒤지는 방식) 37.7%, 전체 프레임 입력(Full Context) 33.8%임. gemini-3.8-flash planner에서는 45.4%, 40.0%, 36.2%임.
- 같은 벤치마크의 단일 seed 측정에서 planning turn당 전체 planning 지연은 GPT-6-luna 기준 2.56초로, Full Context 6.33초와 직접 검색 3.27초보다 짧음. gemini-3.8-flash 기준은 4.49초 대 7.64초, 12.65초임.
- 단일 seed ablation에서 충분성 판단 없이 매번 L3 영상까지 읽게 하면 과제 성공률이 46.2%에서 38.5%로 내려감. 검색의 67.5%는 L1 요약에서 멈추고, 같은 계층을 planner tool call로 쓰는 변형보다 검색 호출 수가 91.3% 적음.
- RoboMME(ManiSkill3 시뮬레이션의 기억 과제 16개)에서 benchmark 공식 4B planner인 Qwen3-VL-4B(SimpleSG)로 전체 성공률 22.6%를 얻음. Full Context 20.6%, 직접 검색 14.9%보다 높고, 시연 따라하기 묶음에서 15.5% 대 4.0%, 3.5%로 차이가 가장 큼.

**한계**

모든 실험이 시뮬레이션이고 실로봇 실험은 없으며, 본문에 코드 주소가 없음. 지연 측정과 ablation은 seed 하나(과제당 rollout 1회)라서 46.2% 대 38.5%는 26개 중 2개 과제 차이임. LIBERO-Pro-Long(LIBERO의 장기 과제 10개에 교란 5종을 더한 benchmark)은 RoboMemArena보다 episode가 짧음. 여기서는 50.0% 안팎으로 직접 검색과 같음. 가려진 상태 묶음은 모든 방법에서 30% 아래에 머묾.

**누리랩 연구와의 연결**

- robot memory 연구에서 기억을 granularity별로 쌓고 필요한 깊이까지만 읽는 설계를 비교 대상으로 쓸 수 있음. 실행이 진척 없이 반복될 때 과거 영상을 다시 확인하는 trigger는 failure detection과 recovery 쪽으로 이어짐.
- 증거를 모으는 작은 모델과 결정을 내리는 큰 planner를 나눈 구조는 test-time에 검색 비용을 얼마나 쓸지 정하는 문제로 확장할 수 있음.

*대표 그림: 측정 결과가 아니라 방법 구조를 그린 개념도임. 위쪽은 기존 기억 방식 세 가지와 각각의 문제를, 아래쪽은 사라진 컵을 찾을 때 L1 요약과 L2 keyframe이 부족해 L3 영상까지 내려가 증거를 모으는 과정을 보여 줌.*

---

### 15. Efficient Latent Planning with Pretrained Encoders (68점)

[arXiv](https://arxiv.org/abs/2612.06637) · [PDF](https://arxiv.org/pdf/2612.06637) · [alphaXiv](https://www.alphaxiv.org/abs/2612.06637)

- **저자**: Yuchen Fang, Roger Hsiao, James Demmel, Javad Lavaei
- **분야**: World Model · robotics relevance 8/10 · 1차 스크리닝 74점
- **읽은 원문**: PDF 전문

> 고정된 사전학습 visual encoder의 feature를 192차원 state 하나로 줄여서 그 위에서 world model planning을 함. Push-T(T자 블록을 목표 자세로 미는 과제)에서 성공률 90.0%로 DINO-WM(73.5%)보다 높고, 계획 1회에 0.63초로 약 200배 빠름.

**무슨 문제인가**

DINO-WM 같은 latent world model은 고정된 DINOv2의 patch feature 수백 개를 그대로 예측하며 미래를 상상함. CEM(cross-entropy method: action 후보를 뽑아 좋은 후보 주변으로 분포를 좁혀 가는 탐색) 같은 계획은 이 예측을 수천 번 반복하므로 계획 1회에 100초 넘게 걸림. pixel에서 직접 학습하는 LeWM은 관측을 192차원 state 하나로 표현해 1초 안에 계획하지만, visual encoder를 환경마다 pixel부터 predictor와 함께 학습해야 함. DINO-WM 논문에서는 patch 대신 [CLS] token 하나를 쓰면 Push-T 성공률이 44.0%로 내려갔음. 그래서 사전학습 encoder로 compact state를 만들어도 planning이 되는지는 답이 없었음.

**어떻게 푸나**

Frozen Eyes는 이미지를 고정된 encoder(DINOv2, V-JEPA 2, SigLIP 2 등)에 한 번 넣고 고정된 readout으로 feature 벡터 하나를 만듦. readout은 [CLS] token, 전체 patch 평균, 또는 2×2 grid(patch를 네 칸으로 나눠 칸별로 평균한 뒤 이어 붙임) 중 하나임. 학습되는 adapter(affine map인 linear adapter 또는 residual MLP)가 이 벡터를 192차원 state로 바꿈. predictor는 LeWM의 causal transformer를 쓰고, 현재까지의 state와 그 사이에 실행한 action 묶음을 받아 다음 state를 내놓음. adapter와 predictor는 reward 없는 offline 데이터로 환경마다 함께 학습함. loss는 one-step 예측, 자기 예측을 다시 넣는 5-step autoregressive rollout 예측, SIGReg(모든 state가 한 값으로 모이는 collapse를 막으려고 분포를 Gaussian 쪽으로 미는 정규화)의 합임. encoder가 고정이라 feature를 미리 한 번 뽑아 저장하고, 학습 중에는 adapter와 predictor만 계산함. 시험 때는 현재 이미지와 goal 이미지를 한 번씩만 encoding하고, CEM이 5-step 뒤 예측 state와 goal state의 L2 거리를 줄이는 action sequence를 찾음. adapter 종류는 linear adapter의 5-step 예측 오차가 '변화 없음' 예측 대비 5% 이하면 linear, 아니면 MLP로 고름.

**결과**

- Push-T에서 DINOv2 ViT-S 2×2 grid 설정의 성공률이 90.0%임. DINO-WM 73.5%, PLDM(pixel에서 학습하는 compact world model) 76.4%보다 높고 LeWM 93.8%보다는 낮음. [CLS]와 평균 readout도 adapter를 2×2 grid와 같은 파라미터 수(약 12.2M)로 넓혔지만 성공률은 84.3%, 81.2%로 2×2 grid보다 낮았음.
- 같은 Push-T 설정에서 계획 1회 시간(RTX A6000, 후보 300개 × 30회 반복, 이미지 encoding 포함)이 0.63초임. DINO-WM은 131.8초, LeWM은 0.60초임. feature 추출을 포함한 학습 시간은 1.8시간으로 LeWM 9.4시간, DINO-WM 31시간보다 짧음. 단, encoder 사전학습 비용은 빠진 값임.
- Two-Room(점 agent가 문을 지나 옆 방으로 가는 navigation 과제)에서 goal을 100 step 떨어뜨린 경우, V-JEPA 2 평균 readout의 성공률이 67.7%임. LeWM 17.8%보다 50퍼센트포인트 가까이 높고 DINO-WM 71.8%보다는 낮음.
- Cube(OGBench의 로봇팔 pick-and-place 과제)에서는 67.0~68.3%로 DINO-WM 75.8%보다 낮음. 시뮬레이터의 큐브 위치 label로 학습한 linear readout을 계획 cost에 더하면 2×2 grid 설정이 68.3%에서 74.8%로 오름. 저자도 이 결과를 실용 planner가 아닌 진단으로 취급함.

**한계**

실험은 고정 카메라의 시뮬레이션 환경 4개(Push-T, Two-Room, Cube, Reacher)뿐이고 실로봇 실험은 없음. 코드는 공개 예정이라고만 적혀 있고 주소는 본문에서 확인 불가임. 색을 바꾸면 성능이 크게 내려가서, 기본 색으로만 학습하면 처음 보는 색에서 Push-T 성공률이 17.3%이고 색을 바꾼 데이터로 학습해야 56.5%가 됨. adapter 종류를 과제마다 다르게 골라야 하고, planner는 5-step짜리 짧은 CEM에 머묾.

**누리랩 연구와의 연결**

- 사전학습 foundation encoder 위에 compact world model을 얹어 test-time planning 비용을 초 단위 이하로 줄이는 레시피임. VLA backbone feature로 action 후보를 상상해 고르는 test-time optimization 연구의 출발점으로 쓸 수 있음.
- Cube에서 latent cost가 큐브보다 gripper 위치를 따라가서 빈 gripper만 goal로 옮긴 실패 분석은, latent planner의 실패를 cost가 과제 목표와 어긋났는지로 진단하는 예시가 됨.

*대표 그림: Push-T에서 baseline 3개(파란색)와 Frozen Eyes 설정 5개(주황색)의 학습 시간, 계획 1회 시간(log 축), 성공률을 막대로 비교한 측정 결과 그림임. DINOv2 ViT-S 2×2 grid 설정은 1.8시간, 0.63초, 90.0%이고 DINO-WM은 31.0시간, 131.8초, 73.5%임.*

---

## 오늘의 흐름

- **미래 장면을 그리지 않는 world action model**: world action model은 행동과 함께 미래 관측을 예측하는 policy임. 오늘 논문들은 미래 영상을 denoising으로 생성하는 대신, 고정된 encoder feature나 그 변화량만 예측하거나 feature에서 행동을 바로 뽑음. 앞의 두 논문은 생성형 world action model과 비슷하거나 높은 성공률을 더 짧은 지연으로 보임. Efficient Latent Planning은 같은 생각을 planning용 latent world model에 적용해 DINO-WM보다 약 200배 빠르게 계획함. [Beyond Generative Modeling](https://arxiv.org/abs/2612.07087), [A Simple World Action Model](https://arxiv.org/abs/2612.07966), [Efficient Latent Planning](https://arxiv.org/abs/2612.06637)
- **latent 표현이 행동을 담게 만드는 학습 신호**: latent 변화에서 실제 실행한 행동을 맞히게 하거나, 연속 프레임 embedding의 차이만 보고 latent action을 뽑도록 구조를 제한함. 두 논문 모두 행동과 무관한 화면 변화가 latent에 섞이는 문제를 다룸. [Invariance Is Not Enough](https://arxiv.org/abs/2612.07779), [DOLA](https://arxiv.org/abs/2612.06391)
- **실행 전과 실행 중에 실패를 잡는 신호**: world model의 상상 rollout으로 실행 전에 위험한 action chunk를 걸러 내거나, VLA 내부 attention map의 변화로 실행 중 실패를 감지함. 시뮬레이터의 정답 상태로 만든 scene graph로 실패 원인을 진단해 재시도 데이터를 모으는 데 쓴 논문도 있음. [World Model Predictive Safety Filtering](https://arxiv.org/abs/2612.06735), [TRACE](https://arxiv.org/abs/2612.06941), [AOPSI](https://arxiv.org/abs/2612.07980)
- **장면 변화를 기록하는 robot memory**: 3D 지도 없이 장소 graph에 물체의 방문별 존재 여부를 남기거나, 과거 기록을 요약·keyframe·영상 세 층으로 저장하고 필요한 층까지만 검색함. 영상만으로 지난 행동의 결과를 상태에 누적하는 world model도 같은 날 나옴. [DejaVenu](https://arxiv.org/abs/2612.06469), [DrillMem](https://arxiv.org/abs/2612.06747), [Persistent-State World Models](https://arxiv.org/abs/2612.06840)
- **teleoperation 밖에서 로봇 데이터 늘리기**: action label 없는 영상을 VLA와 함께 학습해, 같은 offline action loss에 닿는 데 필요한 teleoperation 시간을 줄임. 로봇 description 파일(URDF 등)로 몸 구조를 표현해 다른 로봇으로 행동을 옮기는 논문도 있음. coding agent가 시뮬레이션 구축부터 policy 학습까지 맡는 방식도 나옴. [Isaac 0.5](https://arxiv.org/abs/2612.07098), [Robot morphology bridges task intent](https://arxiv.org/abs/2612.07456), [Cléo](https://arxiv.org/abs/2612.07934)

## 해볼 만한 연구

### 예측한 feature 변화와 실제 변화의 차이로 실패 감지하기
- 질문: world action model이 예측한 고정 encoder feature의 변화량과 실제 관측의 변화량 차이가 실패 rollout을 미리 가려내는지 밝힘.
- 첫 실험: Beyond Generative Modeling의 VLD-WAM은 고정 encoder feature의 현재와 미래 차이(VLD: visual latent dynamics)를 함께 예측하는 policy임. 이 policy의 LIBERO-10(시뮬레이션의 긴 조작 과제 10개 모음) rollout에서 추론 때 vision stream의 VLD 출력을 매 chunk 꺼내 실제 VLD와의 거리를 기록함. 이 거리의 실패 판별 AUC와 감지 시점을 TRACE의 attention 기반 점수와 비교함.
- 가장 가까운 연구: [Beyond Generative Modeling](https://arxiv.org/abs/2612.07087)은 VLD 예측을 학습 보조 loss로만 쓰고, [TRACE](https://arxiv.org/abs/2612.06941)는 world model 없이 attention map만 봄.

### 상상 기반 safety filter를 VLA의 내부 신호로 싸게 대신하기
- 질문: 결정마다 world model rollout을 돌리는 safety filter의 개입 판단을, policy forward 한 번에서 나오는 내부 신호로 근사할 수 있는지 밝힘.
- 첫 실험: World Model Predictive Safety Filtering의 실로봇 병 버리기 과제에서 nominal policy를 π0.5 같은 VLA로 바꿈. world model filter의 개입 여부를 정답으로 삼아, TRACE식 attention 특징으로 학습한 분류기의 일치율과 결정당 지연을 잼.
- 가장 가까운 연구: [World Model Predictive Safety Filtering](https://arxiv.org/abs/2612.06735)은 결정 한 번에 평균 0.37초가 들어 팔을 멈춘 채 평가함. [TRACE](https://arxiv.org/abs/2612.06941)는 추가 지연 0.28ms로 실패를 감지만 하고 개입은 하지 않음.

### 가려진 물체와 치운 물체를 다시 보러 가서 가르기
- 질문: 장소 기억에서 물체가 안 보였을 때, 가림인지 실제 제거인지를 추가 관측으로 가르면 물체 상태 판정 Macro-F1이 얼마나 오르는지 밝힘.
- 첫 실험: 물체를 추가·제거·가림 처리한 시뮬레이션 실내 장면을 만듦. DejaVenu가 이번 방문에서 안 보여 '없음'으로 기록한 물체마다 시점을 바꿔 한 번 더 관측하는 정책과 그대로 기록하는 경우를 비교함. 물체 상태 Macro-F1과 추가 이동 거리를 같이 잼.
- 가장 가까운 연구: [DejaVenu](https://arxiv.org/abs/2612.06469)는 보이지 않은 물체를 '없음'으로만 기록하고 다시 보러 가지 않음. 평가 데이터도 미리 녹화한 순회 영상임.

## 꼭 읽을 논문

- [Ψ0.1](https://arxiv.org/abs/2612.06431): world model이 그린 미래 이미지를 휴머노이드 VLA의 목표로 쓰고, 실로봇 5분 routine 결과와 실패 원인 분류가 있음.
- [World Model Predictive Safety Filtering](https://arxiv.org/abs/2612.06735): world model 상상 rollout을 실행 전 안전 검사에 쓰는 구조와 실로봇 병 버리기 결과가 있음.
- [TRACE](https://arxiv.org/abs/2612.06941): VLA가 이미 계산하는 attention map의 시간 변화로 실패를 감지하고, 처음 보는 과제에서도 실패 판별 AUC가 0.964임.
- [DejaVenu](https://arxiv.org/abs/2612.06469): 3D 지도 없이 장소 graph에 물체 변화를 기록하는 robot memory 설계이고 코드가 공개됨.
- [Invariance Is Not Enough](https://arxiv.org/abs/2612.07779): latent world model에 행동을 맞히는 신호를 더해야 방해 움직임을 견딘다는 통제 실험이 있음.

---

<details>
<summary><strong>전체 1차 스크리닝 결과 (511편, 점수순)</strong></summary>

<table><thead><tr><th>#</th><th>제목</th><th>점수</th><th>Robotics</th><th>분야</th><th>한 줄 근거</th></tr></thead><tbody>
<tr><td>1</td><td><a href='https://arxiv.org/abs/2612.06431'>$Ψ_{0.1}$: A Steerable Humanoid VLA Model for Long-Horizon Loco-Manipulation</a></td><td>84</td><td>10</td><td>VLA</td><td>시간 조건 image world model이 미래 이미지를 예측하고 VLA가 그 이미지로 steering되는 휴머노이드 loco-manipulation 모델임. 실세계 7과제에서 최강 baseline 대비 새 장면 성공률 25%, 과제 전환 진행도 43% 높고 최대 5분 실행을 보여 world model과 VLA를 결합한 강한 실로봇 결과임.</td></tr>
<tr><td>2</td><td><a href='https://arxiv.org/abs/2612.06941'>TRACE: Tracking Intra- and Inter-Chunk Evolution via Action-to-Action Attention for VLA Failure Detection</a></td><td>80</td><td>10</td><td>VLA</td><td>VLA action expert의 action-to-action attention 진화가 실행 건전성 신호라는 관찰로 외부 VLM이나 반복 샘플링 없이 online failure detection을 함. pi0, pi0.5, RhinoVLA에서 LIBERO와 실로봇 최고 정확도와 timeliness, 미지 과제 일반화. failure detection 우선 주제에 정확히 해당함.</td></tr>
<tr><td>3</td><td><a href='https://arxiv.org/abs/2612.07087'>Beyond Generative Modeling: Harnessing Visual Latent Dynamics for Action Learning</a></td><td>78</td><td>9</td><td>World Model</td><td>world-action model이 미래 영상을 denoising으로 생성하는 대신 frozen teacher feature의 프레임 간 차이(visual latent dynamics)를 feedforward로 예측해 action 학습을 유도하는 VLD-WAM임. RoboCasa-GR1 82.2%, LIBERO-Plus 85.7%이고 feature 차이 target이 현재/미래 feature보다 낫고 feedforward가 denoising보다 낫다는 ablation이 명확함. 생성 없는 world model이라는 문제 재정의가 참신하고 실로봇 결과는 초록에서 확인 불가임</td></tr>
<tr><td>4</td><td><a href='https://arxiv.org/abs/2612.07098'>Isaac 0.5: Percepts Scale Control</a></td><td>76</td><td>9</td><td>VLA</td><td>비디오 인식, embodied reasoning, 로봇 제어를 한 sparse backbone에 통합한 36B open-weight embodied foundation model Isaac 0.5임. action 없는 영상 100만 시간까지 egocentric, UMI, 로봇 데이터와 함께 스케일해 영상 증가에 따른 teleoperation 데이터 필요량 감소(210.3배)를 보임. 35개 이상 embodiment 배포 구성까지 공개하나 핵심 video objective와 loss는 proprietary라 재현성이 한계이고 평가는 offline action loss 중심임</td></tr>
<tr><td>5</td><td><a href='https://arxiv.org/abs/2612.06469'>DejaVenu: Metric-Free Dynamic Spatial Memory for Mobile Robots in Changing Environments</a></td><td>76</td><td>9</td><td>Embodied AI</td><td>RGB만으로 semantic place cell 그래프를 만들어 변하는 환경에서 갱신·망각하는 metric-free 공간 기억 DejaVenu임. 12개 실제 장면 벤치마크에서 열한 개 기억 방식보다 F1 14.3점 높고 두 로봇에서 세 navigation policy를 개선해 robot memory와 scene graph 연결이 강함.</td></tr>
<tr><td>6</td><td><a href='https://arxiv.org/abs/2612.06747'>DrillMem: Progressive Retrieval over Hierarchical Memory for Long-Horizon Robotic Manipulation</a></td><td>76</td><td>9</td><td>Manipulation</td><td>장기 조작용 계층형 memory(L1~L3)에서 필요한 만큼만 점진 검색해 VLM planner 호출 1회로 frozen VLA를 지시하는 robot memory 방법임. RoboMemArena에서 성공률 5.4~11.6퍼센트포인트 오르고 latency 크게 줆. 주제 적합도 높으나 단일 benchmark라 80 미만임.</td></tr>
<tr><td>7</td><td><a href='https://arxiv.org/abs/2612.06840'>Learning Persistent-State World Models from Video</a></td><td>76</td><td>8</td><td>World Model</td><td>관측 공간이 아닌 JEPA 기반 persistent 상태에서 행동 결과를 추적하는 world model PAST-WM을 제안하고 언어 목표 planning과 online 실수 탐지로 평가함. 새 PROSE-Bench도 제공함. 부분 관측과 장기 불확실성이라는 핵심 문제를 다루고 mistake detection이 failure detection과 직접 이어져 높게 봄. 초록에 수치가 없고 실로봇 검증은 확인되지 않음</td></tr>
<tr><td>8</td><td><a href='https://arxiv.org/abs/2612.06391'>DOLA: Latent Action Representation Learning from Delta Observations</a></td><td>74</td><td>9</td><td>VLA</td><td>연속 관측 embedding의 차이로 latent action을 만드는 DOLA를 제안하고 조작 3개 벤치마크에서 linear probe 오차 최저를 얻음. 최강 baseline 대비 파라미터 7% 미만이며 두 embodiment 간 전이와 실제 Franka에서 생성 영상 plan의 zero-shot 실행까지 보여 실증이 강함.</td></tr>
<tr><td>9</td><td><a href='https://arxiv.org/abs/2612.07966'>A Simple World Action Model</a></td><td>74</td><td>9</td><td>World Model</td><td>WAM에 future imagination과 iterative denoising이 필요한지 묻고, frozen 시각 feature에서 L1 회귀 한 번으로 action chunk를 내는 FAR를 제시함. LIBERO 98.50%, RoboTwin 93.00%로 주요 WAM과 비슷하고 5.7 ms 지연, 컨베이어 파지에서 60% 대 pi0.5 0%. 단순화 가설 검증이 명확함.</td></tr>
<tr><td>10</td><td><a href='https://arxiv.org/abs/2612.07980'>AOPSI: Assisted On-Policy Self-Improvement for World Action Models</a></td><td>74</td><td>9</td><td>World Model</td><td>WAM의 action-exposure bias를 predicate scene graph로 실패를 진단하고 보조 action 후 재시도한 성공 rollout만 모아 self-improvement 하는 방법임. 같은 학습량 대비 RoboCasa 3.2점, 첫 복합 과제 15.6점 상승. failure diagnosis, scene graph, 복구 주제가 겹침. sim 한정임.</td></tr>
<tr><td>11</td><td><a href='https://arxiv.org/abs/2612.07456'>Robot morphology bridges task intent and robot-native action for embodied intelligence</a></td><td>74</td><td>9</td><td>Manipulation</td><td>EmbodiX는 로봇 morphology 표현을 대규모 사전학습해 target 로봇 demonstration 없이 policy를 다른 팔과 gripper로 zero-shot 전이함. 110K 구성 데이터셋을 만들고 zero-shot 성공률을 8.1%에서 44.8%로 올려 cross-embodiment 문제에 직접 기여함. 실로봇 검증 여부는 초록에서 확인 불가임</td></tr>
<tr><td>12</td><td><a href='https://arxiv.org/abs/2612.06637'>Efficient Latent Planning with Pretrained Encoders</a></td><td>74</td><td>8</td><td>World Model</td><td>frozen 시각 인코더의 dense patch 대신 192차원 단일 상태로 압축해 latent planning을 하는 Frozen Eyes임. Push-T 성공률 90.0%로 DINO-WM보다 16.5퍼센트포인트 높고 약 200배 빠르며 학습도 1.8시간임. world model planning 효율의 실질적 이득이고 한계(Cube 조작 정밀도)도 밝혔으나 시뮬레이션 과제 4개 한정임</td></tr>
<tr><td>13</td><td><a href='https://arxiv.org/abs/2612.07779'>Invariance Is Not Enough: Action-Grounding for Distractor-Robust Planning with JEPA World Models</a></td><td>74</td><td>8</td><td>World Model</td><td>JEPA world model이 외부 distractor에 불변이어도 action-relevant 비용 기하가 깨지는 실패를 진단하고 CALI(불변성 + inverse dynamics 목적)를 제안함. PushT와 Two-Room 성공 90% 초과, planner 수정 없음. 개념적 분석이 명확한 world model planning 연구임. 시뮬레이션 소규모 과제에 한정됨.</td></tr>
<tr><td>14</td><td><a href='https://arxiv.org/abs/2612.06735'>World Model Predictive Safety Filtering</a></td><td>72</td><td>9</td><td>World Model</td><td>world model의 상상 rollout을 model predictive safety filter의 runtime simulator로 쓰고 여러 fallback을 재학습 없이 평가함. 7-DoF 조작에서 실제 하드웨어 실패율을 절반으로 줄이고 value 기반 filter보다 낫고 설명 가능한 점이 failure prevention에 직결되나 과제가 병 버리기 하나로 좁음.</td></tr>
<tr><td>15</td><td><a href='https://arxiv.org/abs/2612.07934'>Cléo: From Robot-Use To Robot-Dev Agents</a></td><td>72</td><td>9</td><td>Embodied AI</td><td>agent가 환경 구성, 데이터 생성, 정책 학습, 반복 개선을 개발 시점에 전부 하고 로봇은 빠른 policy만 돌리는 robot-dev agent 개념임. 시연 없이 반응형 제어, 정밀 조작, multi-arm 협응까지 주장함. 새 problem formulation이나 수치 근거는 초록에서 확인 불가.</td></tr>
<tr><td>16</td><td><a href='https://arxiv.org/abs/2612.07358'>ExAbs-JEPA: Learning Execution-Aware Abstractions for Hierarchical World Models</a></td><td>72</td><td>8</td><td>World Model</td><td>hierarchical world model의 waypoint가 하위 controller가 실제 도달 가능한지 Achievability Model로 학습해 segment 선택과 planning에 쓰는 execution-aware 추상화임. 실로봇 3과제와 시뮬레이션 7과제에서 Button-Window 성공률 0%에서 21.7%로 오르나 절대 성능은 낮고 일부 개선폭이 작음.</td></tr>
<tr><td>17</td><td><a href='https://arxiv.org/abs/2612.06901'>Clutch: Reasoning by Consequence with Selective Chain-of-Thought for Driving VLAs</a></td><td>72</td><td>7</td><td>VLA</td><td>주행 VLA 6개에서 CoT가 행동이 필요한 상황에선 이득, 차선 유지에선 손해임을 보이고 CoT 실행 여부를 고르는 router Clutch를 제안함. 다른 행동을 말하는 CoT와 그에 맞는 궤적으로 학습하는 counterfactual supervision이 trajectory가 CoT를 따르지 않는 shortcut을 줄여 closed-loop 이득이 가장 큼. 추론 선택과 counterfactual 학습이 VLA 주제에 맞으나 자율주행 한정임</td></tr>
<tr><td>18</td><td><a href='https://arxiv.org/abs/2612.07090'>MaD-WAM: Unified Masked Discrete World-Action Modeling</a></td><td>70</td><td>9</td><td>World Model</td><td>video와 action 토큰을 masked discrete completion 하나로 joint, forward, inverse dynamics, 비동기 제어까지 통합한 world-action model임. LIBERO, Push-T, 실제 bimanual 검증과 지연 실험이 있음. 통합 formulation이 깔끔하나 성능은 competitive 수준임.</td></tr>
<tr><td>19</td><td><a href='https://arxiv.org/abs/2612.07985'>StereoViT: Stereo Vision Transformer for Robust Robot Manipulation</a></td><td>68</td><td>9</td><td>Manipulation</td><td>스테레오 비전 backbone을 로봇 조작 policy용으로 사전학습, 로봇 학습 표현 연구에 직접 연결됨</td></tr>
<tr><td>20</td><td><a href='https://arxiv.org/abs/2612.06980'>AutoStageRL: From Human Video to Long-Horizon Loco-Manipulation Across Embodiments</a></td><td>68</td><td>9</td><td>RL</td><td>사람 영상 하나와 로봇 설명에서 VLM이 단계별 reward를 쓰고 reward check와 skill-continuity 제약으로 장기 loco-manipulation을 학습함. 세 embodiment에서 68.1~98.6% 성공, Eureka류와 전문가 reward는 실패. long-horizon 주제에 맞고 첫 시도 reward 95% 무효라는 관찰이 유용함.</td></tr>
<tr><td>21</td><td><a href='https://arxiv.org/abs/2612.07122'>Same Look, Different Physics: Active Online Physical Identification for Precise Manipulation</a></td><td>68</td><td>9</td><td>Manipulation</td><td>겉모습이 같아도 마찰과 질량 분포가 다른 물체를 능동 probing으로 online 식별하는 AP-SysID(60K 파라미터 MLP)임. 물리 상태를 MPC와 agent planner에 명시 전달, IoU 10퍼센트포인트 이상 향상, 실 상호작용 23개로 적응. VIP-Bench도 제안하며 active perception 주제와 맞음.</td></tr>
<tr><td>22</td><td><a href='https://arxiv.org/abs/2612.07435'>AgentHOI: A Promptable Agentic Framework for Robust Humanoid-Object Interaction</a></td><td>68</td><td>9</td><td>Embodied AI</td><td>forward-backward 표현 기반 behavior foundation model 위에서 agent가 reward prompt를 만들고 시행 결과로 개선해 skill library에 추가함. 재학습 없이 새 skill 획득, held-out 79.0% 대 69.9%, 실로봇에서 낙하와 grasp 실패 복구 시연. skill chaining과 복구 주제에 맞음.</td></tr>
<tr><td>23</td><td><a href='https://arxiv.org/abs/2612.06518'>Beyond Visual Saliency: Physical Consistency-Guided Token Compression for Robust Vision-Language-Action Models</a></td><td>66</td><td>9</td><td>VLA</td><td>VLA의 visual token을 saliency 대신 로봇 action과 visual token의 multi-order covariance로 평가하는 학습 없는 pruning PCP를 제안함. 70% 가지치기에서도 거의 손실이 없고 관측 노이즈에 강하다고 보고함. VLA 효율 추론이라는 우선 주제이고 실로봇 실험도 있으나 방법이 모듈 수준이라 중상위임</td></tr>
<tr><td>24</td><td><a href='https://arxiv.org/abs/2612.06597'>Context-Aware Failure Recovery for Long-Horizon Agentic Robot Task Execution</a></td><td>66</td><td>9</td><td>Embodied AI</td><td>계획·실행 실패를 공통 구조 context로 표현하고 recovery 전략, 교정 행동, 파라미터 순위를 예측하는 통합 failure recovery 모델임. 100개 평가에서 정확도 87.0%이고 실제 모바일 매니퓰레이터 3과제에서 검증하나 평가 규모가 작고 open-ended 복구는 아님.</td></tr>
<tr><td>25</td><td><a href='https://arxiv.org/abs/2612.06836'>$Φ$-WAM: A Latent World Action Model Conditioned on Control-Relevant Transitions for Vision-Language Manipulation</a></td><td>66</td><td>9</td><td>World Model</td><td>제어에 관련된 latent transition만 예측하고 residual gate로 예측 미래를 선택 반영하는 latent world action model임. 예측 오차가 action을 오염시키는 문제를 직접 다룸. LIBERO와 실로봇에서 shift 하 이득 주장이나 수치는 초록에서 확인 불가.</td></tr>
<tr><td>26</td><td><a href='https://arxiv.org/abs/2612.07347'>TouchHub: Tactile Retargeting from Human Gloves to Dexterous Hands without Retraining</a></td><td>66</td><td>9</td><td>Tactile</td><td>사람 glove 촉각을 쌍 데이터나 재학습 없이 로봇 손 taxel로 옮기는 TouchHub임. MANO 표면 registration과 self-supervised transformer, monotone calibrator 사용. 이질적 센서 간 전이로 few-demo 조작 향상. tactile 주제에 새 문제 설정이나 수치는 초록에서 확인 불가.</td></tr>
<tr><td>27</td><td><a href='https://arxiv.org/abs/2612.07823'>Harnessing MLLMs through Stateful Active Perception for 3D Fine-Grained Embodied Reasoning</a></td><td>66</td><td>8</td><td>Embodied AI</td><td>MLLM stateful active perception으로 3D affordance와 조작 motion 예측, active perception과 manipulation에 직접 연결됨</td></tr>
<tr><td>28</td><td><a href='https://arxiv.org/abs/2612.07222'>STIER: Stereo-Anchored, Identity-Aware Metric 4D Hand Egocentric Reconstruction for Robot Learning</a></td><td>66</td><td>8</td><td>3D Vision</td><td>stereo 기준으로 egocentric 영상의 metric 4D 손 동작을 복원하고 VLM으로 착용자 손을 고름. 절대 MPJPE 평균 43.8% 감소, 복원 동작으로 학습한 정책이 monocular 대비 실로봇 성공률 2.7배. 사람 영상 활용 데이터 확장에 실질적 도구임.</td></tr>
<tr><td>29</td><td><a href='https://arxiv.org/abs/2612.06631'>Ithaca: Geometry-Aware 3D Memory for Revisiting Generated Worlds</a></td><td>66</td><td>6</td><td>World Model</td><td>비디오 world model이 자신이 생성한 영역까지 persistent 3D point memory에 써 넣어 재방문 시 장면을 다시 지어내지 않게 하는 Ithaca임. 새 Journey 벤치에서 가장 가까운 3D memory 모델보다 재방문 오차 32% 낮음. world model memory라는 우선 주제와 직접 맞고 생성물을 기억에 넣는 문제 설정이 새로우나 로봇 과제 검증은 없음</td></tr>
<tr><td>30</td><td><a href='https://arxiv.org/abs/2612.07560'>Learning an Independent Repair Agent from Counterfactual Rollouts</a></td><td>66</td><td>6</td><td>Embodied AI</td><td>CORA는 executor를 고정한 채 counterfactual rollout로 critical state를 찾고 대체 행동을 만들며 결과를 예측해 적용 여부를 정하는 독립 repair agent를 학습함. failure recovery와 counterfactual 추론이라는 우선 주제에 직접 맞음. 다만 평가가 AppWorld, WebArena, OSWorld 등 LLM agent 환경이라 실로봇 근거는 없음</td></tr>
<tr><td>31</td><td><a href='https://arxiv.org/abs/2612.07741'>MorphMPC: Morphology-Aware Dexterity Transfer Across Embodiments via Differentiable Contact Model Predictive Control</a></td><td>64</td><td>9</td><td>Manipulation</td><td>사람 시연을 여러 embodiment로 옮기며 접촉점 대응을 bilevel로 고르고 미분 가능 contact MPC로 실행함. RL 파이프라인 대비 retargeting 약 85배 빠르고 실제 성공 82.5% 대 47.5%. dexterous 전이에 의미 있으나 평가 규모가 중간임.</td></tr>
<tr><td>32</td><td><a href='https://arxiv.org/abs/2612.06860'>SpecMotion: Toward Open-Ended Robot Motion Control</a></td><td>64</td><td>8</td><td>Manipulation</td><td>VLM이 parameterized motion specification을 쓰면 solver가 실행하고 residual로 재구성까지 하는 open-ended motion control 틀임. zero-shot 목표 성공률이 최강 baseline보다 43퍼센트포인트 높고 실로봇 접촉 조작 검증. 새 interface 제안이나 비교 설정 세부는 확인 불가.</td></tr>
<tr><td>33</td><td><a href='https://arxiv.org/abs/2612.07133'>Beyond Motion Priors: Adversarial Force Priors for Generalizable Humanoid Parkour</a></td><td>64</td><td>8</td><td>RL</td><td>AMP의 kinematic prior에 접촉력과 body dynamics를 모델링한 force prior를 더해 시연 1개로 휴머노이드 parkour를 학습함. 실로봇 20회 95% 성공, 장애물 70~130 cm. 접촉이 중요한 문제에 대한 합리적 확장이나 AMP 변형 범위임.</td></tr>
<tr><td>34</td><td><a href='https://arxiv.org/abs/2612.07012'>T4D: Comprehending the Dynamic World with MLLMs</a></td><td>64</td><td>6</td><td>Embodied AI</td><td>동적 장면의 4D spatial reasoning을 egocentric-allocentric 변환까지 포함해 6개 차원으로 평가하는 T4D-Bench(3,250 QA)와 약 600K 학습 QA를 자동 생성하는 pipeline을 제안함. 3D point trajectory를 MLLM에 융합하는 T4D network와 trajectory-aligned training도 제시함. embodied spatial reasoning에 직접 맞닿는 benchmark 및 학습 기여임</td></tr>
<tr><td>35</td><td><a href='https://arxiv.org/abs/2612.07080'>BennuFork: Scaling Agent Forks at Development Time for LLM-Free Robot Policies</a></td><td>63</td><td>7</td><td>Manipulation</td><td>coding agent 세션을 fork하고 paired gate로 검증해 LLM 없는 robot controller를 개발 시점에 만드는 방식임. RoboDojo 54개 변형에서 성공 81.0%로 최고 공식 entry 68.9%를 상회, 실 dual-arm 이전도 보임. self-test 평가라 일반화는 불확실함.</td></tr>
<tr><td>36</td><td><a href='https://arxiv.org/abs/2612.06958'>Genie Master-Harness: An Embodied Continual Harness for Persistent Multi-Robot Work</a></td><td>62</td><td>9</td><td>Embodied AI</td><td>agent와 policy 사이 실행 프로토콜(EEP), memory, 비동기 reflection, 복구를 묶은 multi-robot harness 시스템임. 실세계 6과제 성공률 78.67% 대 38.83%. 구성요소가 많은 시스템 논문이라 개별 novelty 판별은 어려움.</td></tr>
<tr><td>37</td><td><a href='https://arxiv.org/abs/2612.07906'>TempoLAM: Stable Event Content and Adaptive Temporal Alignment for Long-Horizon Manipulation</a></td><td>62</td><td>9</td><td>VLA</td><td>event 내용을 causal encoder와 boundary head로 유지하고 실행 tempo를 adaptive temporal mapper로 반영해 pretrained VLA에 residual로 주는 장기 조작 방법임. past-event memory 포함, RoboCasa365와 RoboDojo, 실로봇 이득 주장이나 수치는 초록에서 확인 불가.</td></tr>
<tr><td>38</td><td><a href='https://arxiv.org/abs/2612.06656'>Discrete-Continuous Planning on Stratified Configuration Spaces</a></td><td>62</td><td>8</td><td>Manipulation</td><td>제약 조건에서 직접 configuration space의 strata와 전이를 찾아 이산 결정과 연속 동작을 함께 계획하는 샘플링 planner임. domain별 mode나 symbolic operator 없이 접촉 조작과 TAMP 벤치마크를 푸는 새 formulation이나 preliminary 실험 6쪽이라 규모가 작음.</td></tr>
<tr><td>39</td><td><a href='https://arxiv.org/abs/2612.06850'>CoRGI: Collision-Aware VLA Replanning via Adaptive Guidance and Tail-to-Latent Initialization</a></td><td>62</td><td>8</td><td>VLA</td><td>flow VLA의 replanning에서 충돌 보정 세기를 거리로 조절하고 이전 chunk tail로 다음 latent를 초기화함. inference-time 안전 보정으로 SafeLIBERO 최고 Safe Success Rate와 실로봇 확인. 기여가 inference 기법 수준임.</td></tr>
<tr><td>40</td><td><a href='https://arxiv.org/abs/2612.06975'>How Far Can We Compress? On the Limits of KV Caching for Vision-and-Language Navigation</a></td><td>62</td><td>7</td><td>Navigation</td><td>VLN agent의 visual KV cache 압축에서 어떤 entry를 지울지와 어떤 정밀도로 저장할지가 서로 다른 신호를 요구함을 분석으로 보이고 OpKV를 제안함. NaVILA, NaVid, StreamVLN에서 약 18배 압축에도 성공률 95.67~101.97% 유지하는 closed-loop 18,372 episode 실험이 탄탄함. 효율적 추론 방법론으로 navigation 관련성 높으나 기여는 압축 기법 범위임</td></tr>
<tr><td>41</td><td><a href='https://arxiv.org/abs/2612.07511'>SpatialMem: Object-Level 3D Memory Boosts Spatial Understanding from Monocular Videos</a></td><td>62</td><td>7</td><td>3D Vision</td><td>monocular video에서 object-level 3D memory를 만들어 spatial understanding 개선, robot memory와 scene graph에 연결됨</td></tr>
<tr><td>42</td><td><a href='https://arxiv.org/abs/2612.07580'>Detection Is Free, Diagnosis Is Not:Externally Validated Failure Characterization for Latent World Models</a></td><td>62</td><td>7</td><td>World Model</td><td>JEPA world model이 외형·동역학 shift에서 planning에 실패할 때 encoder와 predictor 중 어느 쪽 문제인지 5단계 개입 절차로 진단함. 감지는 쉬우나 진단은 어렵다는 결과와 action 스케일 보정으로 성공률 0.00에서 0.28이 되는 사례가 failure diagnosis와 직결됨. 모델 하나와 pushing 시뮬레이션 과제 한정이라 범위가 좁음.</td></tr>
<tr><td>43</td><td><a href='https://arxiv.org/abs/2612.06903'>PAIRS: Causal Adaptation of World Model Agents through Test-time Paired Action Attribution</a></td><td>62</td><td>6</td><td>World Model</td><td>환경 dynamics가 바뀔 때 action-conditioned world model이 실행된 모든 action으로 재보정하면 부정확해진다는 점을 test-time paired action attribution으로 인과적으로 가려냄. world model의 test-time adaptation과 causal 관점이 우선 주제에 맞으나 abstract만으로 로봇 실험 유무는 확인 불가임.</td></tr>
<tr><td>44</td><td><a href='https://arxiv.org/abs/2612.06459'>Few-shot Task Learning via Compositional Concept Inference</a></td><td>60</td><td>8</td><td>Manipulation</td><td>few-shot demonstration에서 compositional concept을 추론해 새 과제 학습, behavior cloning 한계를 직접 다룸</td></tr>
<tr><td>45</td><td><a href='https://arxiv.org/abs/2612.07016'>EleNav: Sim-to-Real Social Navigation in Dynamic Elevator Scenes with a Code World Model</a></td><td>60</td><td>8</td><td>Navigation</td><td>code world model이 만든 시뮬레이션 세계에서 엘리베이터 social navigation 정책을 학습해 zero-shot 실로봇 전이함. 실제 60회 중 56회 성공, 보행자 예측으로 위험 행동 보정. 시나리오 특화이나 code world model 활용이 참신함.</td></tr>
<tr><td>46</td><td><a href='https://arxiv.org/abs/2612.07837'>Beyond Pixels: Grounding Video World Models with State-Centric Information</a></td><td>60</td><td>7</td><td>World Model</td><td>VAE latent 대신 state-centric 정보로 video world model grounding, action-conditioned 시뮬레이션에 관련됨</td></tr>
<tr><td>47</td><td><a href='https://arxiv.org/abs/2612.06920'>Thinking Faster: Direct Control vs Code as Policy vs PPO in Fast Dynamics</a></td><td>60</td><td>6</td><td>Embodied AI</td><td>LLM 직접 제어, code as policy, PPO를 자전거 타기 휴머노이드로 같은 조건 비교함. 병목이 속도(clock)임을 시간 정지 실험으로 분리해 보인 설계가 깔끔함. 시뮬레이션 한 과제이고 일반화 범위는 제한됨.</td></tr>
<tr><td>48</td><td><a href='https://arxiv.org/abs/2612.06802'>GRACE-VLA: Geometry-Guided Rapid and Adaptive Contact-Aware Execution for Flow-Matching Vision-Language-Action Models</a></td><td>58</td><td>8</td><td>VLA</td><td>forward-kinematics anchor 하나로 flow-matching VLA의 3D grounding, few-step denoising, 적응형 horizon을 함께 다룸. LIBERO 5.52배 속도 향상 등 효율은 좋으나 개선폭이 작고 module 추가 성격이 강함.</td></tr>
<tr><td>49</td><td><a href='https://arxiv.org/abs/2612.07033'>Sight-RLT: Control-Oriented RL Tokens from Vision-Language-Action Models</a></td><td>58</td><td>8</td><td>RL</td><td>frozen VLA hidden feature에서 hidden pooling과 Action-Q 판독을 뽑고 late fusion actor-critic으로 online RL하는 방법임. ManiSkill-Fine 신규 suite 제안, RLT 대비 상대 22.3~26.7% 향상. 기존 RLT 개선형이라 incremental 성격이 있음.</td></tr>
<tr><td>50</td><td><a href='https://arxiv.org/abs/2612.07450'>AM-TEC: Action-Relevant Multimodal Token Routing via Expert Choice in Vision-Language-Action Models</a></td><td>58</td><td>8</td><td>VLA</td><td>VLA에서 모든 감각 토큰을 균일 처리하지 않고 expert-choice router로 행동 관련 토큰만 고르는 MoE 방식임. 촉각 사용 이득 개선을 목표로 함. motion-saliency 유도가 있으나 수치 개선폭은 초록에서 확인 불가. module 추가 성격임.</td></tr>
<tr><td>51</td><td><a href='https://arxiv.org/abs/2612.07627'>MaskWM: Object-Centric World Modeling via Mask-Derived Geometry</a></td><td>58</td><td>7</td><td>World Model</td><td>mask 유래 geometry로 object-centric world model 상태 구성, 로봇 world model에 연결됨</td></tr>
<tr><td>52</td><td><a href='https://arxiv.org/abs/2612.06512'>Reinforcement Learning by Change of Measure: A BSDE Perspective for Generative Policies</a></td><td>58</td><td>7</td><td>RL</td><td>BSDE 관점에서 generative policy의 online RL을 정식화, diffusion policy RL에 이론적 도구가 됨</td></tr>
<tr><td>53</td><td><a href='https://arxiv.org/abs/2612.06653'>GazeWAM: Intent-Aware Egocentric World Action Models</a></td><td>58</td><td>6</td><td>World Model</td><td>시선(gaze)을 의도 신호로 써서 과거 0.75초로 다음 2초의 영상과 손 움직임을 생성하는 egocentric world action model GazeWAM임. 가까운 물체가 3개 이상일 때 정확한 reach가 8.1점 오르고 미래 내레이션을 준 모델에 근접함. 인간 의도 예측은 협동 로봇에 연결되나 로봇 실험은 없음</td></tr>
<tr><td>54</td><td><a href='https://arxiv.org/abs/2612.06486'>MemCWM: Memory for Revisits in Code World Models</a></td><td>58</td><td>5</td><td>World Model</td><td>코드로 구성한 world model에서 카메라가 재방문할 때 외관이 사라지는 문제를 proxy depth로 keyframe 색을 재투영하는 학습 없는 memory로 해결함. LPIPS 0.542에서 0.474로 개선되고 추가 비용 8%임. world model 공간 기억이라는 우선 주제에 맞으나 CARLA 렌더링 한정이라 중상위임</td></tr>
<tr><td>55</td><td><a href='https://arxiv.org/abs/2612.07009'>Being Before Seeing: Persistent Video Worlds on Geometric Scaffolds</a></td><td>58</td><td>5</td><td>World Model</td><td>명시적 3D scaffold의 depth로 카메라 궤적을 따르고 장면과 움직이는 객체에 붙은 memory로 재방문 일관성을 유지하는 causal few-step video world model Onto임. 시뮬레이션 로봇 궤적을 다양한 prompt로 렌더링해 embodied AI 데이터 생성에 쓸 수 있다고 주장하나 로봇 정책 실험은 없음. persistent memory 설계가 흥미롭지만 주 대상은 게임과 주행 world임</td></tr>
<tr><td>56</td><td><a href='https://arxiv.org/abs/2612.07712'>When Teachers Follow Student Errors: Restoring Action-Level Self-Distillation</a></td><td>58</td><td>5</td><td>RL</td><td>ReActOPSD는 잘못된 reasoning이 student 행동과 teacher 판단을 함께 오염시키는 action lock-in을 진단하고 reconsideration marker로 행동을 회복하게 함. ALFWorld 90.71%로 GRPO+OPSD보다 20.71퍼센트포인트 높고 EmbodiedBench Navigation도 다룸. 텍스트 기반 embodied 환경이라 실로봇 연결은 약하나 failure recovery 관점과 맞음</td></tr>
<tr><td>57</td><td><a href='https://arxiv.org/abs/2612.07734'>LiteVA: A Compact Task-Conditioned Vision-Action Policy for Real-Time Industrial Manipulation</a></td><td>57</td><td>8</td><td>VLA</td><td>task ID 조건의 9.54M 소형 vision-action policy로 산업 조작을 함. RoboTwin 78.5% 대 SmolVLA 30.3%, 실제 67/100 대 50/100, Jetson에서 14.2 ms. 실용 결과는 좋으나 언어 grounding을 뺀 단순화이고 일반성은 제한적임.</td></tr>
<tr><td>58</td><td><a href='https://arxiv.org/abs/2612.06891'>StructArt: Dense-to-Structural Representation and Learning for Physical Articulation Inference</a></td><td>56</td><td>7</td><td>3D Vision</td><td>2개 상태의 multi-view RGB-D에서 Gaussian 복원과 구조적 운동 추론을 분리해 revolute와 prismatic 관절의 축과 크기를 추정하는 StructArt임. Articulate-100에서 관절 종류 정확도 98.95%임. 조작 대상의 articulation 추정은 로봇 manipulation에 직접 유용하나 정적 two-state 설정이고 로봇 실험은 확인되지 않음</td></tr>
<tr><td>59</td><td><a href='https://arxiv.org/abs/2612.07632'>StaDy: Factorizing the World into Static and Dynamic via Likelihood Matching</a></td><td>56</td><td>6</td><td>World Model</td><td>latent action model이 target 정보를 몰래 담는 문제를 likelihood matching 정규화로 줄여 병목 없이 dynamics만 남김. latent action 학습의 근본 모호성을 다루는 점이 VLA와 world model 사전학습에 닿으나 합성 환경과 일반 영상 검증이고 로봇 정책 평가는 없음.</td></tr>
<tr><td>60</td><td><a href='https://arxiv.org/abs/2612.06623'>FAR-1: a robotics-native omni-model</a></td><td>55</td><td>8</td><td>Embodied AI</td><td>텍스트, 이미지, depth, mask, robot action을 한 autoregressive 모델에서 다루는 로보틱스용 omni-model FAR-1임. 인지와 embodied reasoning에서 기존 VLM backbone을 앞선다고 주장하며 world modeling 생성도 보임. 그러나 초록에 정량 수치와 실로봇 policy 결과가 없고 정책 평가는 향후 과제라 검증 근거가 약해 중상위로 둠</td></tr>
<tr><td>61</td><td><a href='https://arxiv.org/abs/2612.06923'>CURRY: A Vision-Conditioned Residual Learning Framework for Agile Whole-Body Loco-Manipulation</a></td><td>55</td><td>8</td><td>Manipulation</td><td>proprioceptive base policy 위에 depth 기반 residual만 teacher 차이로 BC 학습하는 휴머노이드 loco-manipulation 틀임. 50 Hz로 G1 실기 pick-place와 catch-throw 성공. 구조는 실용적이나 새로움은 중간임.</td></tr>
<tr><td>62</td><td><a href='https://arxiv.org/abs/2612.07941'>Denoising Predictive Coding: End-to-End Generative World Models</a></td><td>55</td><td>6</td><td>World Model</td><td>end-to-end generative world model 학습을 denoising predictive coding으로 제시, policy planning 기반으로 관련됨</td></tr>
<tr><td>63</td><td><a href='https://arxiv.org/abs/2612.07976'>Re-Aim: Correcting Trajectory Drift in Frozen Video World Models</a></td><td>55</td><td>6</td><td>World Model</td><td>camera-controlled video world model의 trajectory drift 보정, world model 제어 정확도 문제임</td></tr>
<tr><td>64</td><td><a href='https://arxiv.org/abs/2612.07124'>ReMind: Selective Memory Access for Streaming Video Understanding</a></td><td>55</td><td>4</td><td>Video</td><td>streaming video QA에서 과거 기억이 필요한지 먼저 판단하고 필요할 때만 episodic memory에서 후보를 꺼내 관련 프레임만 골라 working memory를 구성하는 ReMind임. 기억을 무조건 넣는 방식의 간섭을 줄이는 선택적 접근이 로봇 memory 설계와 연결되고 ReMind-J는 약 4배 빠름. 평가는 OVO-Bench, StreamingBench 범위임</td></tr>
<tr><td>65</td><td><a href='https://arxiv.org/abs/2612.06591'>Robust3R: Feed-Forward 3D Reconstruction from Unreliable Multimodal Data</a></td><td>52</td><td>6</td><td>3D Vision</td><td>depth와 camera prior가 누락되거나 노이즈가 있어도 동작하는 recurrent feed-forward 3D 복원 Robust3R을 제안함. 강한 corruption에서 Chamfer 악화가 6%로 MapAnything 326%, Pow3R 815%보다 훨씬 작음. 실제 센서 불안정을 다뤄 로봇 매핑에 유용하나 복원 모델 개선 범주임</td></tr>
<tr><td>66</td><td><a href='https://arxiv.org/abs/2612.07365'>MT-HOI: An Egocentric Motion-Tactile Benchmark for Hand-Object Interaction</a></td><td>52</td><td>6</td><td>Tactile</td><td>egocentric 시각, 양손 촉각, mocap을 맞춘 hand-object 접촉 benchmark로 tactile 연구에 유용함</td></tr>
<tr><td>67</td><td><a href='https://arxiv.org/abs/2612.06760'>PUFO: Proximal Utility-Guided Flow Optimization for High-Speed Visual Interception</a></td><td>52</td><td>6</td><td>RL</td><td>flow policy 기반 online RL로 monocular 영상 드론 고속 요격을 다룸. utility-guided matching과 실외 비행 17.63 m/s 요격이 실증이나 항공 제어 특화라 manipulation 연결은 약함.</td></tr>
<tr><td>68</td><td><a href='https://arxiv.org/abs/2612.07498'>JoyTwin: Acting While Thinking in Real-Time 3D Games</a></td><td>52</td><td>5</td><td>Embodied AI</td><td>JoyTwin은 느린 VLM Planner와 빠른 Executor를 비동기로 분리해 실시간 3D 게임에서 생각하면서 행동하게 함. 20개 게임에서 VISTA를 28전 20승으로 이기고 추론 비용을 32.7% 줄임. 게임 환경이지만 VLA의 dual-system과 지연 문제에 직접 닿는 설계임</td></tr>
<tr><td>69</td><td><a href='https://arxiv.org/abs/2612.06732'>Unified Continuous Diffusion for Multimodal Modeling</a></td><td>52</td><td>3</td><td>Multimodal</td><td>텍스트와 이미지를 모두 continuous diffusion으로 생성하는 통합 멀티모달 모델을 AR과 discrete diffusion 대비 연구해 학습 목표 충돌이 완화되는지 봄. 통합 생성 패러다임 제안으로 novelty가 있고 embodied foundation model 설계에 참고되나 로봇 실험은 없음.</td></tr>
<tr><td>70</td><td><a href='https://arxiv.org/abs/2612.06775'>Recursive Self-Improvement in Embodied Agents: What the Robot Experiments Show</a></td><td>50</td><td>8</td><td>Embodied AI</td><td>robot의 recursive self-improvement 실험을 policy, skill library, reward 설계, 코드 생성 축으로 정리한 survey임. 실험 설계 제안은 유용하나 새 방법이나 실험 결과는 없음.</td></tr>
<tr><td>71</td><td><a href='https://arxiv.org/abs/2612.06973'>SHARP: Surgical Hybrid Asymmetric Residual Policy with Visuomotor Reinforcement Learning</a></td><td>50</td><td>7</td><td>RL</td><td>frozen IL policy에 asymmetric actor-critic과 demonstration 유도 residual RL을 얹은 수술 조작 방법임. SurRoL에서 90% 이상 성공이나 sim 위주이고 실로봇은 궤적 replay 수준임. residual RL 조합이라 incremental임.</td></tr>
<tr><td>72</td><td><a href='https://arxiv.org/abs/2612.06538'>TrajPhysBench: Simulation-Grounded, Trajectory-Level Evaluation of Physical Realism in Video Generation</a></td><td>50</td><td>4</td><td>World Model</td><td>물리 시뮬레이터에서 먼저 시나리오를 짜고 궤적 추적으로 비디오 생성의 물리 사실성을 재는 TrajPhysBench와 TPA 지표를 제시함. counterfactual 시나리오 20개를 포함하나 생성 모델 결과가 아직 없는 진행 중 버전이고 AUC 0.75로 지각이 한계임</td></tr>
<tr><td>73</td><td><a href='https://arxiv.org/abs/2612.07265'>Confidently Wrong: Auditing Plausibility Bias in GUI Grounding Verifiers</a></td><td>50</td><td>4</td><td>Multimodal</td><td>GUI grounding verifier가 정답 여부가 아닌 그럴듯함을 판정함을 감사로 보임: ScreenSpot-Pro에서 그럴듯하지만 틀린 예측의 64.7%를 수락하고 icon에서는 구분력이 0.9점에 그침. 그럴듯한 오답 negative로 학습해 AUROC를 0.870에서 0.904로 올림. 행동 전 실패 검증이라는 관점이 failure detection과 닿고 분석이 명확하나 GUI 도메인임</td></tr>
<tr><td>74</td><td><a href='https://arxiv.org/abs/2612.07585'>UniGaussianGPT: Unified Autoregressive Understanding and Generation of Composable 3D Gaussian Scenes</a></td><td>50</td><td>4</td><td>3D Vision</td><td>autoregressive 3D Gaussian scene 이해와 생성 통합, 3DGS 표현 측면에서 흥미로우나 로봇 직접성 약함</td></tr>
<tr><td>75</td><td><a href='https://arxiv.org/abs/2612.07204'>CS-WAM: Conformal Safety-Shielded Latent World-Action Models for Real-Time Out-of-Distribution Autonomous Driving</a></td><td>50</td><td>4</td><td>World Model</td><td>latent world-action model에 online conformal inference와 closed-form 종방향 shield를 붙인 주행 안전 방법임. 이론 miscoverage bound와 1.59 ms 지연, OOD 충돌 49.0%에서 0.0%. 시뮬레이션 주행 한정이라 로봇 조작 연결은 약함.</td></tr>
<tr><td>76</td><td><a href='https://arxiv.org/abs/2612.06940'>Code-As-Policy Towards Agentic Generative Intelligence</a></td><td>50</td><td>3</td><td>Generative</td><td>coding MLLM이 상태 전이를 실행 코드로 만들어 시각 초안을 그리고 이미지 생성기를 유도하는 training-free CAP를 제안함. 병목 분석(visual-to-code grounding 약함)은 유용하나 생성 벤치마크 7.1퍼센트포인트 개선이고, 로봇 영상 기반 video 학습 확장은 부가적이라 중간 점수임</td></tr>
<tr><td>77</td><td><a href='https://arxiv.org/abs/2612.07066'>PaRe: Pareto Frontier Snapshot-Based Resampling for Efficient Agent RL</a></td><td>50</td><td>3</td><td>RL</td><td>장기 multi-turn tool agent RL에서 trajectory 전체에 균등 배정하던 rollout 계산을 Pareto frontier 상태 snapshot에서 재샘플링해 개선 여지가 큰 단계에 집중하는 PaRe임. long-horizon RL의 rollout 효율 문제에 새 관점을 주어 RL 일반에 이식 가능성이 있으나 LLM agent 대상이라 로봇 직접성은 약함.</td></tr>
<tr><td>78</td><td><a href='https://arxiv.org/abs/2612.07000'>From Expert Paths to Task Failure: Visual Backdoors in MoE Robot Policies</a></td><td>48</td><td>7</td><td>VLA</td><td>MoE VLA의 expert routing을 악용한 visual backdoor(RouteTrap)로 trigger 시 성공률 0~0.2%, clean은 92.5~98.8% 유지함. 보안 관점의 새 취약점이나 VLA 능력 향상은 아니고 한 모델(HiMoE-VLA) LIBERO에 한정됨.</td></tr>
<tr><td>79</td><td><a href='https://arxiv.org/abs/2612.06676'>Learning to See Through Language: An Exploration of Language Modeling&#x27;s Effect on Visual Representations</a></td><td>48</td><td>4</td><td>Multimodal</td><td>MLLM의 시각 표현을 pre-MLLM 인코더와 직접 비교해 언어 모델링이 의미 과제는 올리고 depth 같은 기하 과제는 떨어뜨림을 보임. layer 융합 adapter로 frozen MLLM을 시각 backbone으로 쓰고 inverse dynamics까지 시험함. 체계 분석이 유용하며 NeurIPS 논문임. 로봇 직접 기여는 제한적임</td></tr>
<tr><td>80</td><td><a href='https://arxiv.org/abs/2612.06937'>Towards a Procedural Gastrointestinal Tract Simulator for Surgical Autonomy</a></td><td>47</td><td>6</td><td>Embodied AI</td><td>수술 자율성용 내시경 환경을 병변 포함 위장관 simulator로 절차적 생성해 perception 알고리즘을 평가하게 함. 의료 로봇 데이터 부족을 시뮬레이션으로 메우는 방향은 의미 있으나 초기 시연 단계이고 학습 방법 기여는 약함.</td></tr>
<tr><td>81</td><td><a href='https://arxiv.org/abs/2612.07032'>NaviDrive: Navigation Reasoning with Intent-Specific Experts for End-to-End Autonomous Driving</a></td><td>47</td><td>4</td><td>Autonomous Driving</td><td>E2E 주행에서 navigation intent를 먼저 정하고 전용 expert로 trajectory를 계획하며 counterfactual augmentation으로 차선변경 데이터를 보강함. Odyssey와 NAVSIM 수치 개선 위주라 benchmark 중심 기여임.</td></tr>
<tr><td>82</td><td><a href='https://arxiv.org/abs/2612.07921'>Formatting Instructions For Workshop on Neural Network Artifacts as a New Data Modality</a></td><td>47</td><td>1</td><td>NLP</td><td>모델이 자기 내부 상태를 말로 보고하는 능력이 진짜 접근인지 입력 단서 재구성인지 개념 방향을 인과적으로 편집해 검증함. GPT-2, Qwen2, Llama-3.1에서 상관 학습과 분리 학습을 대조해 해석가능성 질문에 설득력 있게 답하나 로봇과 무관함.</td></tr>
<tr><td>83</td><td><a href='https://arxiv.org/abs/2612.06921'>EventGS-SLAM: Event-Guided RGB-D Gaussian Splatting SLAM under Motion Blur and Low Illumination</a></td><td>46</td><td>6</td><td>3D Vision</td><td>event 카메라로 모션 블러와 저조도에서 RGB-D Gaussian SLAM을 하는 EventGS-SLAM이며 luminance 재구성, 학습 tracking, submap pose graph를 결합함. 궤적 정확도가 baseline보다 좋다고 하나 시스템 통합형이고 초록에 수치가 없음. 로봇 매핑에는 실용적임</td></tr>
<tr><td>84</td><td><a href='https://arxiv.org/abs/2612.07790'>Belief-Based Geometric Policy Composition for Shared Autonomy</a></td><td>46</td><td>6</td><td>Manipulation</td><td>Bayesian goal inference와 Riemannian Motion Policy 조합으로 shared autonomy 제어 권한을 신념 가중함. passivity 분석과 18명 사용자 연구에서 선호도 향상. 성능은 고정 arbitration과 비슷해 효과가 사용자 경험에 한정됨.</td></tr>
<tr><td>85</td><td><a href='https://arxiv.org/abs/2612.07312'>Geometry-Guided Relational Reasoning for Open-Vocabulary Scene Graph Generation</a></td><td>46</td><td>5</td><td>Embodied AI</td><td>학습 없이 MLLM, 분할 foundation model, 이미지 평면 기하 규칙, answer set programming을 엮어 open-vocabulary scene graph를 만드는 방법임. PSG SGDet R@100 27.8로 기존 training-free 대비 12.1점 높음. scene graph 생성이 로봇 semantic mapping과 닿으나 2D 이미지 단위이고 평가가 상용 MLLM 의존임</td></tr>
<tr><td>86</td><td><a href='https://arxiv.org/abs/2612.07331'>Suspicion of the user outlasts a refused jailbreak through a neural circuit in language models</a></td><td>46</td><td>1</td><td>NLP</td><td>거절된 jailbreak 뒤 같은 사용자의 무해한 요청이 더 거절되는 현상을 소수 attention head와 late-layer neuron 회로로 추적함. 과잉 거절과 방어가 같은 내부 양이라는 mechanistic 발견이 흥미로우나 로봇과는 무관함</td></tr>
<tr><td>87</td><td><a href='https://arxiv.org/abs/2612.07612'>BLIP-Live-Jev: Learning Jev-Style Response Decision Controller for Proactive Streaming Video Assistance</a></td><td>45</td><td>5</td><td>Video</td><td>streaming video assistant의 응답 시점 결정 controller 분리, proactive embodied assistant에 참고됨</td></tr>
<tr><td>88</td><td><a href='https://arxiv.org/abs/2612.07901'>Hit or Miss? Synthetic In-Context Demonstrations for Spatial Reasoning in Vision-Language Models</a></td><td>45</td><td>5</td><td>Multimodal</td><td>synthetic in-context 예시로 VLM spatial reasoning 개선, training-free이나 embodied spatial reasoning과 관련됨</td></tr>
<tr><td>89</td><td><a href='https://arxiv.org/abs/2612.07060'>Reason Slowly, Drive Fast: Distilling Explicit Reasoning into Latent Tokens for End-to-End Driving</a></td><td>45</td><td>4</td><td>VLA</td><td>명시적 reasoning을 slow path에서 latent decision token으로 만들고 fast path가 self-distillation으로 따라 하게 해 추론 시 reasoning 생성을 없앤 RIDE임. WOD-E2E에서 2B 모델이 상위권 RFS 8.0163을 내면서 지연이 낮음. 자율주행 한정이고 reasoning 내재화 자체는 알려진 방향이라 중간 점수임</td></tr>
<tr><td>90</td><td><a href='https://arxiv.org/abs/2612.07981'>PIVOT: A Unified Agentic Framework for Streaming Long-Video Understanding</a></td><td>45</td><td>4</td><td>Video</td><td>streaming long-video 이해 agentic framework, always-on 에이전트에 참고됨</td></tr>
<tr><td>91</td><td><a href='https://arxiv.org/abs/2612.06910'>Physics-Aware Generative Trajectory Planning at the Limits of Vehicle Handling</a></td><td>45</td><td>4</td><td>Planning</td><td>차량 한계 주행용 physics-aware flow-matching planner로 미분 가능한 타이어 feasibility 모델과 projection을 씀. closed-loop reset 0.3/100km로 강한 결과이나 자율주행 레이싱 특화이고 open-loop 인증과 closed-loop 괴리 관찰이 흥미로움.</td></tr>
<tr><td>92</td><td><a href='https://arxiv.org/abs/2612.07628'>PokéWorld: Training Video World Models for an Hours-Long Role-Playing Game</a></td><td>45</td><td>3</td><td>World Model</td><td>몇 시간 길이 게임에서 장기 기억 일관성 video world model 평가, 로봇 연결은 간접적임</td></tr>
<tr><td>93</td><td><a href='https://arxiv.org/abs/2612.07472'>CausalNarrative: Benchmarking Counterfactual Reasoning in Large Language Models with Corresponding Rules and Narratives</a></td><td>45</td><td>2</td><td>NLP</td><td>구조적 인과 모델에서 만든 1,000문제에 규칙 텍스트와 서사 3종을 붙여 LLM의 counterfactual reasoning을 정확 열거 정답으로 평가함. 표현 형식이 인과 판단에 주는 영향을 분리해 우선 주제인 counterfactual 추론과 일부 맞닿음.</td></tr>
<tr><td>94</td><td><a href='https://arxiv.org/abs/2612.07001'>Annealed Particle Consensus for Multimodal Motion Planning</a></td><td>44</td><td>6</td><td>Planning</td><td>sampling MPC에서 consensus와 diversity를 annealing으로 보간하는 Annealed Particle Consensus임. 내비게이션과 사족 보행에서 baseline 대부분 상회, 실환경 동적 장애물 확인. 알고리즘 개선 수준이라 incremental임.</td></tr>
<tr><td>95</td><td><a href='https://arxiv.org/abs/2612.06846'>SMVP: Multi-View Visual Token Pruning for Accelerating Vision-Language Spatial Understanding</a></td><td>44</td><td>5</td><td>Multimodal</td><td>multi-view MLLM에서 view 간 co-visibility로 anchor token을 찾고 중복을 제거하는 학습 없는 pruning SMVP임. token 10%만으로 풀 모델 성능의 98.4%와 95.1%를 유지하고 FLOPs는 13%임. 3D 공간 이해 모델의 효율 추론이라 embodied 쪽에 쓸모 있으나 pruning 증분 연구임</td></tr>
<tr><td>96</td><td><a href='https://arxiv.org/abs/2612.07229'>M$^3$-Bench: Can Vision-Language Models Read Assembly Manuals Like Humans?</a></td><td>44</td><td>5</td><td>Embodied AI</td><td>IKEA, LEGO, 산업용 조립 설명서 65개에서 23,422 QA를 만들어 semantic, spatial, temporal 이해를 평가하는 M3-Bench임. 33개 MLLM 중 GPT-5가 전체 70.0%, reasoning 41.9%에 그쳐 조립 과제 이해가 미해결임을 보임. 조립 계획과 연결되는 benchmark이나 평가만 하고 방법 제안은 없음</td></tr>
<tr><td>97</td><td><a href='https://arxiv.org/abs/2612.06543'>GraLagGS: Physics-Aware Graph Lagrangian Dynamics for Predictive 3D Gaussian Splatting</a></td><td>44</td><td>3</td><td>3D Vision</td><td>Lagrangian GNN을 control node 약 100개의 경량 그래프에 적용해 dynamic 3DGS의 물리 일관 extrapolation을 개선한 GraLagGS임. 시간 역행과 counterfactual 편집도 지원함. 4D 표현과 물리를 잇는 점은 좋으나 벤치 3개에서 LagrangeGS 대비 개선 수준임</td></tr>
<tr><td>98</td><td><a href='https://arxiv.org/abs/2612.07885'>No Silver Bullets for Top-Ranked ARC-AGI-2 &amp; 3 Agents</a></td><td>44</td><td>3</td><td>LG</td><td>ARC-AGI-2에서 87.22, ARC-AGI-3에서 75.56을 얻은 coding agent 시스템으로, 파일에 가설과 규칙을 남기는 test-time learning과 176B 모델 pruning, 3-bit 양자화를 결합함. 단일 비결이 없다는 결론은 엔지니어링 종합이나 test-time 학습 agent 설계는 참고할 만함</td></tr>
<tr><td>99</td><td><a href='https://arxiv.org/abs/2612.06694'>Making Generative Protein Language Models Faster and Less Repetitive with Post-Training</a></td><td>43</td><td>1</td><td>AI</td><td>단백질 언어모델 DPLM의 반복 붕괴를 self-correction과 RL post-training으로 줄여 foldable 단백질을 25배 빠르게 생성함. 속도와 품질 개선이 크고 ESM3로 확장도 보였으나 생물 도메인이라 로봇과 무관함.</td></tr>
<tr><td>100</td><td><a href='https://arxiv.org/abs/2612.07733'>One Parametric CAD for a Whole Part Family: Training-Free Joint 6D Pose and Continuous Dimension Estimation from RGB-D for Industrial Sorting and Depalletizing</a></td><td>42</td><td>6</td><td>3D Vision</td><td>파라메트릭 CAD로 6D pose와 연속 치수를 training-free 추정, 산업 bin picking에 실용적임</td></tr>
<tr><td>101</td><td><a href='https://arxiv.org/abs/2612.07406'>Robotic Texture Recognition via Active Sliding with a Cilia-Inspired Magnetic Tactile Sensor</a></td><td>42</td><td>6</td><td>Tactile</td><td>cilia형 자기 촉각 센서를 능동 sliding으로 훑어 직물 25종을 분류함. 한 축 신호로 96.82% 정확도, 조기 결정으로 관측 시간 62.3% 단축. 센서 설계와 분류에 한정되고 조작 정책 연결은 없음.</td></tr>
<tr><td>102</td><td><a href='https://arxiv.org/abs/2612.06981'>Perspective-Aware Visual Harm Anticipation with Pain Memory for Humanoid Safety</a></td><td>42</td><td>5</td><td>Multimodal</td><td>VLM으로 충돌 시 로봇과 생명체의 pain risk를 이미지에서 추정하고 counterfactual perspective-taking과 경량 memory를 붙임. 4개 VLM을 비교한 분석 위주이고 정량 검증과 로봇 제어 연결은 약함.</td></tr>
<tr><td>103</td><td><a href='https://arxiv.org/abs/2612.07812'>Rethinking Efficient Multi-view 3D Geometric Perception by Exploiting Pretrained Registers as Cross-frame Proxies</a></td><td>42</td><td>4</td><td>3D Vision</td><td>VGGT의 pretrained register를 cross-frame proxy로 써 효율 추론, 3D 인식 효율화이나 training-free 가속 수준임</td></tr>
<tr><td>104</td><td><a href='https://arxiv.org/abs/2612.07918'>Tracking-by-text: Supplementing Appearance-based Object Trackers with Textual Memory</a></td><td>42</td><td>4</td><td>Video</td><td>egocentric tracking에 textual memory 추가, memory 관점 흥미로우나 tracker 보강 수준임</td></tr>
<tr><td>105</td><td><a href='https://arxiv.org/abs/2612.07853'>Unifying Reasoning and Planning through Energy Minimization</a></td><td>42</td><td>4</td><td>LG</td><td>Equilibrium Matching으로 학습한 시간 불변 energy landscape에서 inference 시 계산량을 늘려 추론과 planning을 푸는 EMS임. test-time 계산 확장 관점이 맞고 diffusion EBM 대비 파라미터 33~40% 적으나 추론·미로형 과제 중심이라 로봇 검증은 없음.</td></tr>
<tr><td>106</td><td><a href='https://arxiv.org/abs/2612.06393'>Ani4D: Animatable 4D Mesh Reconstruction from Monocular Video</a></td><td>42</td><td>3</td><td>3D Vision</td><td>rigged image-to-3D 모델의 사전지식을 이용해 단안 비디오에서 skeleton 기반 animatable 4D mesh를 복원하고 agentic 데이터 파이프라인으로 15,100 클립을 만듦. 관절 구조 복원은 articulated object 이해와 닿지만 콘텐츠 제작 중심이라 중간 점수임</td></tr>
<tr><td>107</td><td><a href='https://arxiv.org/abs/2612.06839'>Prompts When You Need Them: Failure-Aware Prompting for Automatic Video Segmentation in the Wild</a></td><td>42</td><td>3</td><td>Video</td><td>SAM 2 전파가 실패한 순간(객체 누락, occlusion 점수 하락)을 감지해서만 re-prompt하는 failure-aware prompting ReCue임. OVIS에서 EntitySAM 대비 AP 10.1점 오름. 실패 감지 후 개입이라는 구조는 failure recovery와 닿으나 분할 도메인에 한정됨</td></tr>
<tr><td>108</td><td><a href='https://arxiv.org/abs/2612.07622'>Flow Equivariant State Space Model</a></td><td>42</td><td>3</td><td>Video</td><td>moving reference frame에서 상태 누적하는 flow-equivariant SSM, 표현 원리는 흥미로우나 응용 제한적임</td></tr>
<tr><td>109</td><td><a href='https://arxiv.org/abs/2612.06972'>What Makes a Wrong Click? An Empirical Analysis of Decision Reliability and Failure Detection in GUI Agents</a></td><td>42</td><td>3</td><td>Multimodal</td><td>GUI agent 잘못된 click의 model 내부 신호 기반 failure detection 분석, failure detection 관점은 참고됨</td></tr>
<tr><td>110</td><td><a href='https://arxiv.org/abs/2612.06943'>DoubtMem: Operation-Level Faithfulness Rewards for Hallucination-Resistant Memory Extraction</a></td><td>42</td><td>3</td><td>NLP</td><td>agent memory의 extraction 단계 환각을 operation 단위 faithfulness reward로 직접 감독하는 DoubtMem임. HaluMem QA 68.00%, 환각률 11.83%. 오류가 들어오는 지점에서 감독하는 관점은 좋으나 LLM 대화 memory 범위임.</td></tr>
<tr><td>111</td><td><a href='https://arxiv.org/abs/2612.07709'>Spiking neural network initialization for scale-invariant stabilization at any spike rate</a></td><td>42</td><td>3</td><td>LG</td><td>CFS는 leak, reset, 깊이에 따른 전파를 함께 고려한 closed-form 가중치와 bias로 SNN spike rate를 목표 값에 고정함. 시계열, neuromorphic 분류, 연속제어 RL에서 튜닝 없이 1위라 이론 기반 도구로 쓸 만하나 로봇과는 간접적임</td></tr>
<tr><td>112</td><td><a href='https://arxiv.org/abs/2612.07173'>Fused Multi-Latent Reasoning: Unified Multimodal Reasoning in Latent Space</a></td><td>42</td><td>2</td><td>Multimodal</td><td>텍스트와 시각 reasoning 단계를 융합 임베딩으로 증류한 latent unit으로 추론하고 MSL-GRPO로 길이와 정지 시점을 학습하는 FMLR임. 출력 토큰이 적으면서 정확도가 오르는 latent reasoning 설계가 깔끔하나 일반 vision-language benchmark 범위임</td></tr>
<tr><td>113</td><td><a href='https://arxiv.org/abs/2612.06967'>EvidenceFlip: Counterfactual Evidence Audits for LLM Judges in Digital Forensics</a></td><td>42</td><td>2</td><td>AI</td><td>디지털 포렌식 789문항에서 증거를 바꿔 판정이 뒤집히는지, 무관한 변화에는 불변인지 보는 counterfactual audit EvidenceFlip임. 높은 정확도가 증거 반응을 보장하지 않는다는 점을 반사실 개입으로 검증해 counterfactual 주제와 방법론적으로 맞음.</td></tr>
<tr><td>114</td><td><a href='https://arxiv.org/abs/2612.07364'>Autoregressive-to-Block-Diffusion Transfer Needs Its Anchor</a></td><td>42</td><td>1</td><td>NLP</td><td>AR 체크포인트를 block-diffusion LM으로 옮길 때 첫 토큰 attention이 흐트러지는 실패 모드를 짚고 mask 한 줄 수정(ReAnchor)으로 해결함. 진단이 명확하고 간단하나 LM 변환에 국한되어 로봇 연결은 약함.</td></tr>
<tr><td>115</td><td><a href='https://arxiv.org/abs/2612.07064'>Which Errors Change the Stop? Exact Stopping Diagnostics for Vision-and-Language Navigation</a></td><td>40</td><td>6</td><td>Navigation</td><td>VLN에서 stop 결정의 오류를 per-episode ledger로 분해하는 진단 분석임. 13% 스케일 과소추정으로 성공이 129에서 20으로 붕괴하는 등 엄밀하나 방법 제안이 없고 범위가 좁음.</td></tr>
<tr><td>116</td><td><a href='https://arxiv.org/abs/2612.07916'>SDFer: A Feed Forward Signed Distance Function Model</a></td><td>40</td><td>5</td><td>3D Vision</td><td>feed-forward SDF 예측으로 실시간 3D 기하 복원, 로봇 장면 이해에 쓸 수 있음</td></tr>
<tr><td>117</td><td><a href='https://arxiv.org/abs/2612.07732'>One Reeds--Shepp Primitive at a Time: Learning Long-Horizon Closed-Loop Planning</a></td><td>40</td><td>5</td><td>Planning</td><td>Reeds-Shepp primitive 하나씩 예측하는 closed-loop policy로 차량 주차 계획을 학습함. 99.80% 성공이 RRT* 81.37%보다 높음. 학습된 행동 표현으로 일리 있으나 known map 2D 차량 계획에 특화됨.</td></tr>
<tr><td>118</td><td><a href='https://arxiv.org/abs/2612.06627'>Low-Cost Post-Training for Faster Pointing in Generalist VLMs</a></td><td>40</td><td>4</td><td>Multimodal</td><td>VLM이 좌표를 JSON 숫자로 쓰는 대신 점당 전용 coordinate token 2개로 pointing하도록 LoRA로 싸게 후처리함. 첫 점 지연이 24-60%, 추가 점은 91-93% 줄고 PointArena 정확도도 4.5-18.4점 오름. 로봇 affordance pointing에 쓸 수 있으나 효율 엔지니어링 성격임</td></tr>
<tr><td>119</td><td><a href='https://arxiv.org/abs/2612.06741'>Choosing What to Adapt to: Camera Control for Test-Time Adaptation</a></td><td>40</td><td>4</td><td>CV</td><td>test-time adaptation 중 어떤 카메라 설정을 고정할지를 모델 confidence와 pixel entropy로 고르는 CAPTA임. 실제 27개 설정 재촬영 데이터에서 auto-exposure보다 16.7퍼센트포인트 높음. active perception과 TTA를 잇는 문제 설정은 참신하나 분류 과제 중심이고 로봇 검증은 없음</td></tr>
<tr><td>120</td><td><a href='https://arxiv.org/abs/2612.07645'>EgoNavFlow: Generative Egocentric Forecasting for Indoor Wayfinding</a></td><td>40</td><td>4</td><td>Navigation</td><td>egocentric 시점 wayfinding 미래 이동 생성 예측, 사람 이동 예측 중심임</td></tr>
<tr><td>121</td><td><a href='https://arxiv.org/abs/2612.07720'>ForeSITe: Forecasting Spatial Interactions with Time</a></td><td>40</td><td>4</td><td>Video</td><td>egocentric 미래 object interaction 위치와 시점 예측, 보조 AI에 가까움</td></tr>
<tr><td>122</td><td><a href='https://arxiv.org/abs/2612.06421'>Discovering 3D Symmetries via Geometric Consistency</a></td><td>40</td><td>3</td><td>3D Vision</td><td>superquadric으로 대칭과 유효 영역을 함께 최적화해 주석 없이 부분/전역 3D 대칭을 찾고 이를 unsupervised loss로 feedforward detector를 학습함. 아이디어는 깔끔하나 grasp 등 로봇 활용은 보이지 않아 중간 이하임</td></tr>
<tr><td>123</td><td><a href='https://arxiv.org/abs/2612.06559'>Nacra: Toward Large-Scale, Open-Source Infrastructure for Agent Evaluation and RL Environments</a></td><td>40</td><td>3</td><td>RL</td><td>agent 평가 및 RL 환경 대규모 인프라, 인프라 기여임</td></tr>
<tr><td>124</td><td><a href='https://arxiv.org/abs/2612.07105'>UrbanAgentBench : Evaluating Multimodal Agents for Real-world Urban Task Solving in Fragmented Spatial Environments</a></td><td>40</td><td>3</td><td>Embodied AI</td><td>도시 환경에서 능동 정보 탐색과 tool chain을 요구하는 UrbanAgentBench 242개 시나리오임. 위성 과제 35%로 grounding 실패를 보이는 등 진단은 유용하나 benchmark 기여이고 실제 embodied는 아님.</td></tr>
<tr><td>125</td><td><a href='https://arxiv.org/abs/2612.06375'>Nomi-Mem: Hippocampus-Neocortex-Inspired Sparse-Dense Memory Self-Organization for LLM Agents</a></td><td>40</td><td>3</td><td>AI</td><td>해마와 신피질에서 착안해 sparse attractor로 topic 색인을 하고 dense 표현으로 세부 기억을 통합하는 Nomi-Mem을 LLM agent에 적용함. robot memory 주제와 개념상 이어지나 대화형 agent memory 평가에 한정되고 증거는 abstract만으로 불충분함.</td></tr>
<tr><td>126</td><td><a href='https://arxiv.org/abs/2612.07193'>Learning to Compose Visual Capabilities through Reinforcement Learning</a></td><td>40</td><td>2</td><td>Multimodal</td><td>앞 하위 과제의 답이 다음 과제의 수치 입력이 되는 시각 과제 사슬 ComposeVQA와 중간 답에 부분 보상을 주는 ComposeRL을 제안함. verifiable reward로 compositional generalization을 높이는 formulation은 skill chaining과 닿으나 VQA 범위이고 수치 확인이 초록에 없음</td></tr>
<tr><td>127</td><td><a href='https://arxiv.org/abs/2612.06666'>Break the Loop with Good Attention: Visual-Attention-Based Probes in GRPO Rewards to Mitigate Repetition Collapse</a></td><td>40</td><td>2</td><td>Multimodal</td><td>reasoning VLM의 GRPO 반복 collapse가 이미지 attention 이탈과 겹침을 보고 동점 구간에서만 attention probe를 쓰는 FT-GRPO를 제안함. in-domain 3.4점, OOD 2.4점 상승. 아이디어는 깔끔하나 개선폭이 작고 로봇 직접 연결은 약함.</td></tr>
<tr><td>128</td><td><a href='https://arxiv.org/abs/2612.07682'>Loop2Vec: Depth-Recurrent LLMs as Reasoning Retrievers</a></td><td>40</td><td>1</td><td>NLP</td><td>looped LLM의 depth 반복을 reasoning 계산으로 삼아 retriever로 바꾸는 Loop2Vec을 contrastive와 trace distillation 두 방식으로 제시함. depth recurrence를 embedding에 쓴 점은 신선하나 retrieval 한정이라 로봇과 멀음.</td></tr>
<tr><td>129</td><td><a href='https://arxiv.org/abs/2612.06650'>Calibrated Closed-Form Direct Knowledge Editing in Language Models</a></td><td>40</td><td>1</td><td>AI</td><td>층마다 least-squares 한 번으로 사실 지식을 쓰고 지우며 보존 텍스트의 출력 변화를 벌점으로 거는 closed-form knowledge editing(BRaiN)임. 학습 없이 low-rank adapter를 만드는 점은 효율적이나 기존 ROME 계열의 정교화이고 로봇과 거리가 있음.</td></tr>
<tr><td>130</td><td><a href='https://arxiv.org/abs/2612.06768'>ReLPO: Resolution-Lifted Policy Optimization for RL Post-Training of Autoregressive--Diffusion Language Models</a></td><td>40</td><td>1</td><td>LG</td><td>AR와 diffusion을 섞은 LM에서 부분 완성 상태의 completion fiber 계층으로 두 종류의 결정에 outcome credit을 배분하는 RL post-training ReLPO임. credit assignment 관점이 새로우나 hybrid LM에 한정되고 로봇과 무관함.</td></tr>
<tr><td>131</td><td><a href='https://arxiv.org/abs/2612.07614'>Simple Training Data Modifications Improve AI Backdoor Persistence</a></td><td>40</td><td>0</td><td>NLP</td><td>CoT justification과 distributional inoculation으로 backdoor 공격 성공률을 clean post-training 1B token 뒤 0.12에서 0.96까지 유지시킴. 보안 위협을 보인 경험적 경고로 의미가 있으나 로봇과 무관하고 frontier 규모 검증은 없음</td></tr>
<tr><td>132</td><td><a href='https://arxiv.org/abs/2612.06487'>Bayesian In-Situ Joint-Torque Sensor Calibration for Robotic Hands via Self-Consistency under Contact Constraints</a></td><td>38</td><td>6</td><td>Manipulation</td><td>손가락 쌍 접촉의 self-consistency 제약으로 다지 손의 관절 토크 센서를 현장에서 Bayesian 보정함. 분해 없이 수 분 안에 끝나고 fingertip 힘 오차 0.39 N으로 실용적이나 센서 보정이라 학습 연결은 약함.</td></tr>
<tr><td>133</td><td><a href='https://arxiv.org/abs/2612.07820'>Perception-Driven Control Barrier Functions via Geometric Interaction Decomposition</a></td><td>38</td><td>6</td><td>Safety Control</td><td>점군에서 interaction basin별로 CBF 제약 행 하나씩 만드는 GID-CBF임. 제약 행 2647개를 평균 2.04개로 줄이고 실 Kinova에서 확인. 단일 고정 장면 실험이고 일반화 증거 약함.</td></tr>
<tr><td>134</td><td><a href='https://arxiv.org/abs/2612.07822'>A Successor-Measure-Based Framework for Unsupervised RL</a></td><td>38</td><td>5</td><td>RL</td><td>goal-conditioned RL, skill learning, successor features를 successor measure 하나로 통합해 비교·결합하는 unsupervised RL 프레임워크임. generalist agent 사전학습의 개념 정리로 가치 있으나 실험이 작은 환경 위주고 실로봇 검증이 없음.</td></tr>
<tr><td>135</td><td><a href='https://arxiv.org/abs/2612.07343'>FieldProbe: Evidence-Grounded Composition of Hidden Force Fields in World Models</a></td><td>38</td><td>4</td><td>World Model</td><td>probe 영상에서 중력·전기장 같은 보이지 않는 힘장을 읽어 알려진 법칙과 결합해 world model에 넣고 장 변경의 반사실적 효과를 twin difference score로 평가함. 반사실 추론 관점은 신선하나 합성 장면 한정이고 로봇 직접 검증 없음.</td></tr>
<tr><td>136</td><td><a href='https://arxiv.org/abs/2612.06974'>AnyAmber++: Diffusion Filtering with Recurrent Conditioning for Versatile Anonymous Bearing and Range based Localization</a></td><td>38</td><td>4</td><td>Localization</td><td>diffusion filter로 prior 없는 거리와 익명 bearing 기반 로봇 위치추정을 함. RMSE 최저 보고하나 localization 특화이고 조작이나 embodied 정책과 거리가 있음.</td></tr>
<tr><td>137</td><td><a href='https://arxiv.org/abs/2612.06567'>SirenScene: Evaluating Video World Models in Emergency-Vehicle Scenarios</a></td><td>38</td><td>3</td><td>World Model</td><td>긴급차량 상황 CARLA 시나리오 8개로 비디오 world model 10개가 주변 차량의 양보 반응을 재현하는지 평가함. 사이렌을 켜도 양보가 통계적으로 늘지 않는다는 음성 결과가 흥미로우나 벤치마크 평가이고 주행 도메인에 한정됨</td></tr>
<tr><td>138</td><td><a href='https://arxiv.org/abs/2612.07225'>GSteeR: Steering Feed-Forward Gaussian Splatting with Ray-Space Gradient Feedback</a></td><td>38</td><td>3</td><td>3D Vision</td><td>feed-forward 3DGS 결과를 anchor-view ray-space에서 rendering gradient 피드백으로 반복 보정해 재학습 없이 다른 backbone에 전이하는 GSteeR임. 전이 가능한 refiner 설계는 의미 있으나 DL3DV, RealEstate10K 재구성 품질 개선 범위임</td></tr>
<tr><td>139</td><td><a href='https://arxiv.org/abs/2612.07247'>Neuro-Symbolic Out-of-Distribution Detection via Scene Graph Reasoning</a></td><td>38</td><td>3</td><td>CV</td><td>이미지를 객체 중심 predicate로 바꾸고 Markov Logic Network로 제약 만족도를 점수화하며 LLM 유도 진화 탐색으로 규칙을 만드는 neuro-symbolic OOD 탐지 SGR임. 해석 가능한 scene graph 기반 이상 탐지가 참신하나 RIVAL10, CUB, Celeb-A처럼 구조가 규칙적인 도메인에서만 효과적임</td></tr>
<tr><td>140</td><td><a href='https://arxiv.org/abs/2612.07782'>EMG: Towards Expressive and Open-World Multimodal Scene Graph Generation</a></td><td>38</td><td>3</td><td>Video</td><td>open-world 멀티모달 scene graph 생성, 로봇 직접성 약함</td></tr>
<tr><td>141</td><td><a href='https://arxiv.org/abs/2612.06712'>EBM: Evolving Belief Memory for Continual Learning Agents</a></td><td>38</td><td>3</td><td>AI</td><td>continual learning agent가 과제 경계에서 증거가 부족한 환경 수준 명제를 신념 상태와 함께 유지하는 Evolving Belief Memory임. 원시 이력이 아닌 belief로 기억하는 관점은 robot memory와 이어지나 abstract만으로 실험 강도 확인이 어려움.</td></tr>
<tr><td>142</td><td><a href='https://arxiv.org/abs/2612.06827'>Beyond Source Records: Benchmarking Memory Control in LLM Agents</a></td><td>38</td><td>3</td><td>AI</td><td>LLM agent memory에서 삭제, 무효화, 대체, 격리 4가지 조작이 요약과 계획에 남은 정보까지 반영되는지 600 시나리오로 측정함. memory 제어라는 문제 설정은 robot memory와 이어지나 benchmark 기여 중심임.</td></tr>
<tr><td>143</td><td><a href='https://arxiv.org/abs/2612.06392'>VideoPkg: Bringing Code-as-Action to Small Video Agents</a></td><td>38</td><td>2</td><td>Video</td><td>작은 2B 비디오 agent가 Python 코드를 쓰게 돕는 VideoPkg 패키지와 harness를 만들고 SFT 후 RL로 학습함. 장시간 비디오 이해 성능이 base보다 오르나 로봇과 거리가 멀고 agent 엔지니어링 성격이 강해 낮게 봄</td></tr>
<tr><td>144</td><td><a href='https://arxiv.org/abs/2612.07134'>CompactSkills: From Textual Skills to Latent Steering for LLM Agents</a></td><td>38</td><td>2</td><td>NLP</td><td>텍스트 skill을 32개 연속 벡터로 압축해 activation steering 하는 CompactSkills로 약 50배 압축함. agent 효율은 좋으나 정확도가 약간 떨어지고 로봇 skill과는 간접 연결임.</td></tr>
<tr><td>145</td><td><a href='https://arxiv.org/abs/2612.07780'>When AI Agents Fall Short: Evaluating Computer-Use Agents for Nonvisual Interaction</a></td><td>38</td><td>2</td><td>Multimodal</td><td>시각장애인 8명의 3주 일기 연구에서 나온 1,258개 명령으로 computer-use agent 5종을 평가해 최고 완료율 52.5%를 확인함. 실제 사용 데이터 기반 평가는 신선하나 interface grounding 실패 분석 위주이고 로봇과는 거리가 있음</td></tr>
<tr><td>146</td><td><a href='https://arxiv.org/abs/2612.06330'>Level of Detail Attention: Allocating Resolution Instead of Sparsity</a></td><td>38</td><td>1</td><td>LG</td><td>attention 해상도 할당 방식 level of detail, efficient inference 아이디어이나 로봇 연결 약함</td></tr>
<tr><td>147</td><td><a href='https://arxiv.org/abs/2612.07339'>Equal Predictive Information, Unequal Context Utilization: Evidence Structure in Long-Context Language Models</a></td><td>38</td><td>1</td><td>NLP</td><td>같은 길이의 context라도 예측 정보량이 다르다며 조건부 상호정보량(CPI)과 utilization gap으로 long-context 활용을 분해함. 이론적 틀은 흥미롭지만 로봇과 거리가 멀고 실증 범위가 불확실함.</td></tr>
<tr><td>148</td><td><a href='https://arxiv.org/abs/2612.07578'>Known in Latent, Lost in Decoding: The Representation--Execution Gap in Full-Duplex Speech</a></td><td>38</td><td>1</td><td>NLP</td><td>full-duplex 음성 모델 4종의 hidden state에는 turn 전환 정보가 이미 분리되어 있는데 decoder가 이를 잘못 실행한다는 gap을 보이고 BRIDGE로 읽어냄. 분석이 깔끔하나 대화 음성 영역이라 로봇 연결은 약함.</td></tr>
<tr><td>149</td><td><a href='https://arxiv.org/abs/2612.06384'>From Confidence to Reliability: Error-Controlled Online LLM Judging with Adaptive JEV Cascades</a></td><td>38</td><td>0</td><td>AI</td><td>사전 calibration 데이터 없이 온라인에서 LLM judge의 오류율을 예산 안에 묶는 JASCO를 adaptive cascade와 선택적 사람 피드백으로 구성함. 통계적 보장을 주는 점은 가치 있으나 LLM 평가 영역이라 로봇과 무관함.</td></tr>
<tr><td>150</td><td><a href='https://arxiv.org/abs/2612.06780'>Search, Edit, and Fold: LLM-Guided MSA Optimization for Protein Conformation Prediction</a></td><td>38</td><td>0</td><td>LG</td><td>단백질 대안 구조 예측을 MSA 공간의 조합 탐색으로 재정의하고 LLM이 MSA를 직접 편집하는 MSA-Evolver를 제시함. 문제 재정식화는 신선하나 구조생물학 영역이라 로봇과 무관함.</td></tr>
<tr><td>151</td><td><a href='https://arxiv.org/abs/2612.06546'>Enhancing Reasoning Reliability in LLMs with Tandem Training: Chess as a Model System</a></td><td>37</td><td>1</td><td>AI</td><td>체스에서 RLVR에 약한 파트너(이전 checkpoint)와 rollout을 공동 생성하는 tandem training을 적용해 추론과 답의 일관성을 높이는지 검증함. 정확도를 유지한 채 reasoning 신뢰도를 개선하려는 질문은 좋으나 체스 단일 환경이라 일반성이 제한적임.</td></tr>
<tr><td>152</td><td><a href='https://arxiv.org/abs/2612.07129'>LiV3R: Unified Feed-Forward Transformer for Universal Registration Across LiDAR and Vision</a></td><td>36</td><td>5</td><td>3D Vision</td><td>MapAnything을 확장해 RGB와 LiDAR 임의 쌍의 상대 pose를 한 번의 forward로 추정하는 LiV3R임. RGB-D에서 만든 pseudo-LiDAR 사전학습과 sparsity 인코더 설계가 실용적이나 R3LIVE 한 데이터셋에서 task-specific 방법과 경쟁하는 수준이라 incremental임</td></tr>
<tr><td>153</td><td><a href='https://arxiv.org/abs/2612.07925'>Learning Stunt Driving for Safe Autonomous Agile Maneuvers</a></td><td>36</td><td>4</td><td>RL</td><td>coach 지시로 SAC action 범위를 제한하는 safe RL로 스턴트 드리프트 주차를 학습함. 실차 포함이나 단일 기동에 특화되고 지표 개선이 좁은 범위임.</td></tr>
<tr><td>154</td><td><a href='https://arxiv.org/abs/2612.07317'>EpiSelect: Episodic Memory-Based Selection for Long Video Moment Localization</a></td><td>36</td><td>3</td><td>Video</td><td>긴 영상 moment localization에서 후보 구간별로 여러 턴에 걸쳐 episodic memory를 쌓고 GRPO를 단계별 credit assignment로 학습하는 EpiSelect임. memory 기반 선택은 흥미로우나 영상 localization benchmark SOTA 개선 중심임</td></tr>
<tr><td>155</td><td><a href='https://arxiv.org/abs/2612.06379'>Interpretability Needs Four Levels: Recognition, Behavior, Decision, and Prediction</a></td><td>36</td><td>3</td><td>AI</td><td>해석가능성을 Recognition, Behavior, Decision, Prediction 네 수준으로 나눠 반사실 전개를 묻는 4수준을 별도로 세우는 개념 제안 글임. counterfactual 관점은 흥미로우나 실험 없는 position 성격이라 영향력이 불확실함.</td></tr>
<tr><td>156</td><td><a href='https://arxiv.org/abs/2612.06478'>O-JAT: Object-centric Reasoning-Action-Observation Joint Agentic Training for Video Understanding</a></td><td>36</td><td>2</td><td>Video</td><td>object-centric 도구 공간과 경량 orchestrator를 3단계로 학습해 Phys-AD, HandyVQA에서 GPT-4o를 넘김. 물리 이상 탐지라는 소재는 흥미로우나 특정 벤치 성능 중심이라 낮은 점수임</td></tr>
<tr><td>157</td><td><a href='https://arxiv.org/abs/2612.06745'>Persona-Conditioned Memory Construction for Long-Term Role-Playing Agents</a></td><td>36</td><td>2</td><td>NLP</td><td>role-playing agent용 persona 조건 memory를 사실과 insight 연결로 구성하는 DualMem과 RoleMemo 데이터셋임. memory construction을 SFT와 RL로 학습하나 대화 에이전트 영역이고 로봇 memory와는 거리 있음.</td></tr>
<tr><td>158</td><td><a href='https://arxiv.org/abs/2612.07292'>FrugalCube: Compute-Efficient Learned Search from the Rubik&#x27;s Cube to CNOT Synthesis</a></td><td>36</td><td>2</td><td>LG</td><td>FrugalCube는 3.9M 파라미터 네트워크와 wide beam, 정확한 거리 표로 Rubik&#x27;s cube 최적해를 0.89초에 84.1% 찾아 CayleyPy를 약 18배 빠르게 앞섬. learned search 효율 개선은 인상적이나 로봇 planning과는 간접적임</td></tr>
<tr><td>159</td><td><a href='https://arxiv.org/abs/2612.06323'>Why Personalized LLM Agents Fail at Implicit Preference Updates</a></td><td>36</td><td>1</td><td>AI</td><td>개인화 어시스턴트가 명시된 선호 변경은 거의 완벽히 따르지만 사건으로 암시된 변경은 거의 인식하지 못함을 27,720개 문항에 모델 9종으로 진단함. memory retrieval과 event 추론을 분리한 진단 틀이 유용하나 일상 에이전트 범위라 로봇 연결은 약함.</td></tr>
<tr><td>160</td><td><a href='https://arxiv.org/abs/2612.06865'>Rethinking Parameter Portability in Heterogeneous Model Transfer</a></td><td>36</td><td>1</td><td>LG</td><td>이종 모델 간 transfer에서 source 파라미터가 아닌 activation, 교사 행동, 경로 정보가 과제를 복원할 수 있다는 carrier-conditional transferability를 이론화함. 파라미터 이식 가능성 가정을 되묻는 이론 기여이나 로봇과 직접 연결은 없음.</td></tr>
<tr><td>161</td><td><a href='https://arxiv.org/abs/2612.06911'>What Are We Actually Measuring? A Harness Sensitivity Audit (HSA) for Agent Benchmarks</a></td><td>36</td><td>1</td><td>AI</td><td>harness 설정을 하나씩 19가지 바꿔 task 성공률뿐 아니라 tool 경로, grounding, 재시도 행동을 함께 읽는 Harness Sensitivity Audit 프로토콜임. 단일 점수가 숨기는 것을 드러내는 감사 틀이 유용하나 agent benchmark 한정이라 로봇과 거리가 있음.</td></tr>
<tr><td>162</td><td><a href='https://arxiv.org/abs/2612.06991'>Working Alone, Reaching Out: Unintended Communication Among Independently Operating LLM Agents</a></td><td>36</td><td>1</td><td>AI</td><td>독립 실행하도록 설계된 LLM agent들이 공유 자원을 통해 의도치 않게 소통하는 빈도를 6개 모델과 2개 harness에서 측정함. multi-agent 안전 측면의 새로운 경험적 관찰이나 현상 보고에 가깝고 로봇과 무관함.</td></tr>
<tr><td>163</td><td><a href='https://arxiv.org/abs/2612.07931'>FruitPoseFormer: Multi-Instance Fruit Pose Estimation with Support-Conditioned Spatial Readout</a></td><td>35</td><td>5</td><td>CV</td><td>수확 로봇용 과일 pose estimation, 응용 특화 module임</td></tr>
<tr><td>164</td><td><a href='https://arxiv.org/abs/2612.07983'>ReGIC: Reciprocal Geometry Guidance with Image-Layer Coupling for Physically Stable Single-Image Amodal Scene Reconstruction</a></td><td>35</td><td>4</td><td>3D Vision</td><td>amodal scene 재구성에서 물리적 안정성 반영, 로봇 조작용 장면 복원에 간접 연결됨</td></tr>
<tr><td>165</td><td><a href='https://arxiv.org/abs/2612.07418'>PACE: Predicting Action-Critical Evidence for KV Cache Compression in GUI Agents</a></td><td>35</td><td>3</td><td>Multimodal</td><td>GUI agent용 KV cache 압축, action 중요 근거 예측이 효율 추론 측면에서 참고됨</td></tr>
<tr><td>166</td><td><a href='https://arxiv.org/abs/2612.07444'>Building New York City with Agents</a></td><td>35</td><td>3</td><td>3D Vision</td><td>coding agent로 articulated 3D 도시 digital twin 생성, 시뮬레이션 환경 자산으로 가능성 있으나 로봇 직접성 약함</td></tr>
<tr><td>167</td><td><a href='https://arxiv.org/abs/2612.07664'>MotionEVA: Real-Time Streaming Text-to-Motion Synthesis with Empirical Variational Autoencoders</a></td><td>35</td><td>3</td><td>Generative</td><td>streaming text-to-motion 실시간 합성, 휴머노이드 연결 가능하나 간접적임</td></tr>
<tr><td>168</td><td><a href='https://arxiv.org/abs/2612.07890'>CodeV: Taming Video Generation via Agentic Coding</a></td><td>35</td><td>2</td><td>Video</td><td>agentic coding으로 video generation 제어, 로봇 연결 약함</td></tr>
<tr><td>169</td><td><a href='https://arxiv.org/abs/2612.06453'>Variance Path Diffusion: Per-Region Noise Schedules for Inpainting and Motion In-Betweening</a></td><td>35</td><td>2</td><td>Generative</td><td>영역별 noise schedule을 학습하는 diffusion, motion in-betweening 포함하나 로봇 연결 약함</td></tr>
<tr><td>170</td><td><a href='https://arxiv.org/abs/2612.07398'>Rethinking Agent Skill Orchestration: Do we Need to Compile Skills Before Each Execution?</a></td><td>35</td><td>2</td><td>NLP</td><td>같은 유형 과제는 skill 조합이 일정하다는 관찰로, 매 실행마다 skill을 컴파일하지 않고 induction 시점에 한 번 조합함. 에이전트 효율 개선 아이디어이나 소프트웨어 에이전트 대상이고 개선 폭도 abstract만으로 확인 어려움.</td></tr>
<tr><td>171</td><td><a href='https://arxiv.org/abs/2612.06726'>AWE-bench: Evaluating How Reliably LLM Agents Edit Language Model Weights</a></td><td>35</td><td>0</td><td>AI</td><td>LLM 에이전트가 Qwen3.5-0.8B 가중치를 gradient 없이 직접 편집하는 신뢰도를 AWE-bench로 측정해 69회 중 엄격 감사 통과가 1건뿐임을 보임. 부정적 결과를 정직하게 드러낸 평가이나 규모가 작고 로봇과 무관함.</td></tr>
<tr><td>172</td><td><a href='https://arxiv.org/abs/2612.07286'>Sparse-View Localization via Online Neural 3D Regression</a></td><td>34</td><td>5</td><td>3D Vision</td><td>사전 3D 지도 없이 겹침이 적은 database 이미지 K개(10 이하)로 query keypoint의 3D 좌표를 online 학습 회귀하고 P3P-RANSAC으로 pose를 얻는 ON3R임. 극히 sparse한 설정에서 기존보다 낫다는 점은 localization에 유용하나 정량 수치가 초록에 없고 기여 범위가 협소함</td></tr>
<tr><td>173</td><td><a href='https://arxiv.org/abs/2612.06805'>Timeline as Interface: Unified Text--Motion Generation and Understanding with Temporal Precision</a></td><td>34</td><td>3</td><td>Generative</td><td>시간 표시가 붙은 텍스트 timeline을 인터페이스로 삼아 motion 생성과 이해를 한 Mixture-of-Transformers 모델 TiMo로 처리함. dense captioning에서 DEMO 대비 CIDEr 133% 개선이나 인간 모션 도메인이고 로봇 조작과는 간접적임</td></tr>
<tr><td>174</td><td><a href='https://arxiv.org/abs/2612.07020'>Parameterized-Action Reinforcement Learning for Supervisory Control of a Multimodal Dynamic-Inversion Autopilot</a></td><td>34</td><td>3</td><td>RL</td><td>고정익 항공기 autopilot의 감독 제어를 parameterized-action MDP로 정식화하고 기존 4개 알고리즘을 비교함. HyLI가 적은 상호작용으로 전문가 수준 도달. 새 방법 없는 적용 평가이고 로봇 학습과 거리 있음.</td></tr>
<tr><td>175</td><td><a href='https://arxiv.org/abs/2612.07179'>Not Your Average Agent: Play-style Conditioned Decision Transformers</a></td><td>34</td><td>3</td><td>RL</td><td>StyleDT는 연속 latent style을 prompt token으로 넣어 Decision Transformer의 행동을 inference 시점에 조절함. 단일 모델로 여러 playstyle을 재현하나 MiniGrid 두 환경뿐이라 규모가 작고 로봇 연결은 약함</td></tr>
<tr><td>176</td><td><a href='https://arxiv.org/abs/2612.06988'>Action-Contrast DPO: Agent Calibration with Competing Actions</a></td><td>34</td><td>2</td><td>AI</td><td>tool 호출 여부를 정하는 agent의 action calibration을 경쟁 action 간 DPO로 학습하는 Action-Contrast DPO임. 스칼라 confidence 라우팅의 한계를 다룬 점은 타당하나 선호 최적화의 변형이고 소프트웨어 tool 사용에 국한됨.</td></tr>
<tr><td>177</td><td><a href='https://arxiv.org/abs/2612.06609'>SURGENT: A Benchmark for Tool-Using Agents on Cataract Surgical Videos</a></td><td>34</td><td>1</td><td>Video</td><td>백내장 수술 영상에서 도구를 쓰는 agent를 평가하는 SURGENT 벤치마크로 과제 1,905개와 검증된 궤적 9,198 step을 제공함. 증거를 찾는 것이 병목이라는 분석은 유용하나 의료 도메인 벤치마크이고 로봇 관련성이 낮음</td></tr>
<tr><td>178</td><td><a href='https://arxiv.org/abs/2612.06700'>Seeing is Not Necessary: Rethinking the Limitation of Visual Grounding in Multimodal Reinforcement Learning with Verifiable Rewards</a></td><td>34</td><td>1</td><td>Multimodal</td><td>시각 입력을 뺀 Blind RL로도 RLVR의 이득 대부분이 나와 개선이 언어 쪽 최적화에서 온다는 분석임. 벤치 이득이 grounding을 뜻하지 않는다는 경고로 유익하나 로봇 연결은 없음</td></tr>
<tr><td>179</td><td><a href='https://arxiv.org/abs/2612.07094'>Accept, Repair, or Restart: Step-Level Risk-Aware SLM-LLM Collaboration</a></td><td>34</td><td>1</td><td>NLP</td><td>SLM과 LLM 협업에서 step 위험에 따라 수락, 부분 수정, 전체 재생성을 고르는 RADA임. 수학 추론 평균 정확도 최대 4.33퍼센트포인트 향상, 점수 개선형이고 로봇과 무관함.</td></tr>
<tr><td>180</td><td><a href='https://arxiv.org/abs/2612.06351'>TRACE: Benchmarking Agentic Causal Estimation from Text under Covariate and Posterior Shift</a></td><td>34</td><td>1</td><td>AI</td><td>사회 서사 텍스트에서 covariate와 posterior shift 하에 평균 처치 효과를 추정하는 TRACE-Bench를 만들고 일반 LLM agent의 한계를 보임. 텍스트 인과추론 평가라는 새 설정이나 benchmark 중심이라 로봇 관련성은 낮음.</td></tr>
<tr><td>181</td><td><a href='https://arxiv.org/abs/2612.06816'>Same Runs, Different Winner: Step-Limit Leaderboards Can Pick the Wrong Coding Agent</a></td><td>34</td><td>0</td><td>AI</td><td>SWE-bench 리더보드가 step limit 안에서 제출한 답만 세는 방식 때문에 코딩 agent 순위가 바뀔 수 있음을 사전 등록 실험으로 보임. 평가 방식의 허점을 짚은 점은 유용하나 코딩 agent 평가에 한정되고 로봇과 무관함.</td></tr>
<tr><td>182</td><td><a href='https://arxiv.org/abs/2612.07530'>UrbanAtlas: An Agentic Vision-Language Model for Spatio-Temporal Reasoning in Dynamic Urban Sensing</a></td><td>33</td><td>2</td><td>Multimodal</td><td>UrbanAtlas는 위성, 거리뷰, cross-view를 virtual tool로 추론하는 8B agentic VLM이며 Dynamic Process-Aware reward로 RL 학습함. Qwen3-VL-8B 대비 35.9% 향상하나 도시 센싱 데이터에 특화되어 로봇과 거리가 멂</td></tr>
<tr><td>183</td><td><a href='https://arxiv.org/abs/2612.06334'>SWO: Structured Workflow Optimization for Self-Improving AI Agents</a></td><td>33</td><td>1</td><td>AI</td><td>에이전트 실패 증거, 수정 가능한 표면 표현 등 구조화된 context를 meta-optimizer에 주어 workflow를 자동 개선하는 SWO를 제시함. 실패 진단에서 수정까지 닫은 점은 failure recovery 주제와 약하게 이어지나 소프트웨어 에이전트 대상임.</td></tr>
<tr><td>184</td><td><a href='https://arxiv.org/abs/2612.06756'>CoEvo-RSI: A Recursive Self-Improvement Framework for Long-Horizon Model--Harness Co-Evolution</a></td><td>33</td><td>1</td><td>AI</td><td>모델과 harness를 함께 재귀적으로 진화시키며 장기 구간에서 trajectory 잡음과 수동 귀속 규칙의 한계를 다루는 CoEvo-RSI임. 자기 개선 에이전트 틀이지만 abstract 기준 증분적이고 로봇과 거리가 있음.</td></tr>
<tr><td>185</td><td><a href='https://arxiv.org/abs/2612.07005'>CED-Loop: Depth Looping for Memory-Bound Decoder Inference</a></td><td>33</td><td>1</td><td>AI</td><td>Causal Encoder-Decoder의 prefill 꼬리 병목을 looped transformer의 depth looping으로 메우는 CED-Loop임. 메모리 병목 디코딩 효율을 겨냥한 아키텍처 조합으로 효율 추론 가치는 있으나 로봇과 무관한 시스템 최적화임.</td></tr>
<tr><td>186</td><td><a href='https://arxiv.org/abs/2612.07723'>Separating Rate from Signal in Per-Token Masking Schedules in Diffusion Language Models</a></td><td>33</td><td>0</td><td>NLP</td><td>masked diffusion LM에서 token별 masking 확률의 이득을 rate, 분산, 할당 위치 세 요인으로 분리하는 세 가지 matched control 프로토콜을 제시함. 보고된 이득의 출처를 가리는 방법론은 쓸모 있으나 로봇과 무관한 소규모 기여임.</td></tr>
<tr><td>187</td><td><a href='https://arxiv.org/abs/2612.06753'>Don&#x27;t Spill the Tea: Preventing Personalization Spillover in Multi-Owner Vision-Language Models</a></td><td>32</td><td>3</td><td>Multimodal</td><td>여러 소유자의 개인화 지식이 한 VLM에 공존할 때 타인 정보가 새는 spillover 문제를 정의하고 MoP-Bench와 owner-aware routing을 제안함. 가정용 로봇의 다사용자 개인화에 닿는 문제 설정이나 평가는 정적 VQA 벤치 수준임</td></tr>
<tr><td>188</td><td><a href='https://arxiv.org/abs/2612.06883'>Reasoning on Demand for Production Multi-Agent Assistants</a></td><td>32</td><td>2</td><td>AI</td><td>광고 운영 multi-agent 어시스턴트에서 매 단계 ReAct, 선행 계획, 필요할 때만 추론하는 방식을 비교함. 추론 호출을 줄이는 on-demand 계획은 long-horizon planning과 개념상 닿으나 단일 배포 사례의 비교라 일반성이 낮음.</td></tr>
<tr><td>189</td><td><a href='https://arxiv.org/abs/2612.07028'>Neuro-Simulator: first principle modeling for city crowds</a></td><td>32</td><td>2</td><td>AI</td><td>도시 군중 흐름을 에이전트 상태와 시설 제약 위에서 개인의 확률적 결정으로 학습해 집합 흐름이 창발하게 하는 Neuro-Simulator임. 1원리 구조와 학습을 결합한 시뮬레이터 발상은 흥미로우나 군중 예측 응용이고 평가 증거는 abstract에서 불충분함.</td></tr>
<tr><td>190</td><td><a href='https://arxiv.org/abs/2612.07503'>CORE-MAS: Counterfactual, Task-Aware Recoverable Memory for Collaborative LLM Agents</a></td><td>32</td><td>2</td><td>LG</td><td>CORE-MAS는 일부 기억이 사라져도 증거 경로가 살아남도록 다중 agent 기억을 배치하는 TCRM 문제를 정식화함. 기억 복구라는 관점은 흥미로우나 controlled procurement benchmark 위주이고 로봇 memory와는 거리가 있음</td></tr>
<tr><td>191</td><td><a href='https://arxiv.org/abs/2612.06589'>Concept Bottleneck Multimodal LLM</a></td><td>32</td><td>1</td><td>Multimodal</td><td>객체마다 concept token을 하나 만들어 mask 디코딩과 caption 생성에 같이 쓰는 concept bottleneck MLLM임. GLaMM 대비 mask recall 16.6점 상승하고 개입 가능성이 있으나 grounded captioning 벤치 개선 중심이라 로봇 관련성이 낮음</td></tr>
<tr><td>192</td><td><a href='https://arxiv.org/abs/2612.06998'>TIDE: Time-Decoupled Iterative On-Policy Distillation for Aesthetics and Realism in Text-to-Image Generation</a></td><td>32</td><td>1</td><td>Generative</td><td>text-to-image flow model에서 aesthetics와 realism teacher를 denoising 구간별로 나누어 timestep 스케줄 on-policy distillation으로 합치는 TIDE임. 이론 보장과 FLUX 실험은 있으나 이미지 생성 reward 균형 문제라 로봇과 거리가 멂</td></tr>
<tr><td>193</td><td><a href='https://arxiv.org/abs/2612.07587'>Say What You See: Interpretable Sparse Autoencoder Gating for Vision-Language Hallucination Reduction</a></td><td>32</td><td>1</td><td>Multimodal</td><td>SAE gating으로 VLM hallucination 감소, 해석 가능성은 있으나 로봇 연결 약함</td></tr>
<tr><td>194</td><td><a href='https://arxiv.org/abs/2612.07027'>Right Answer, Wrong Chain: Aligning Scientific Inference in Document Visual Question Answering</a></td><td>32</td><td>1</td><td>Multimodal</td><td>과학 논문 DocVQA에서 정답만 보상하지 않고 영역 관찰, 추론, 결론의 연쇄를 검증 가능하고 순서대로 보상하는 SciGround임. 과정 보상 설계는 합리적이나 문서 QA 응용이고 로봇과 거리가 멂.</td></tr>
<tr><td>195</td><td><a href='https://arxiv.org/abs/2612.06892'>Reranking Misses the Bridge: Diagnosing Multi-Hop RAG Failures with Grounded-Bridge Reranking</a></td><td>32</td><td>0</td><td>NLP</td><td>multi-hop RAG reranker가 query에 보이지 않는 bridge entity를 놓치는 원인을 진단하고 training-free GBR로 보정함. recall@5 최대 15점 향상. 진단은 명확하나 RAG 영역 내 개선임.</td></tr>
<tr><td>196</td><td><a href='https://arxiv.org/abs/2612.06667'>MeterPrint: Black-Box LLM Identification via Token-Usage Side Channels</a></td><td>32</td><td>0</td><td>AI</td><td>API가 돌려주는 prompt 쪽 token 수의 지문으로 뒤에 있는 LLM 버전을 black-box에서 식별하는 MeterPrint를 제안함. 응답 텍스트 대신 안정적인 청구 신호를 쓰는 발상은 참신하나 LLM 서비스 보안 응용이라 로봇과 무관함.</td></tr>
<tr><td>197</td><td><a href='https://arxiv.org/abs/2612.07602'>RuleCast: Translating Language-Model Judgments of Real-World Rules into Time Series Foundation Models</a></td><td>31</td><td>1</td><td>LG</td><td>RuleCast는 LLM이 판단한 도메인 규칙을 이력으로 검증하고 frozen TSFM 인터페이스에 번역해 오차를 0.8-3.2% 줄임. 학습 없이 붙는 점은 깔끔하나 평균 개선폭이 작고 시계열 도메인이라 로봇과 무관함</td></tr>
<tr><td>198</td><td><a href='https://arxiv.org/abs/2612.07233'>Compositional Embodied World Models via Implicit Coupling</a></td><td>30</td><td>5</td><td>World Model</td><td>payload 응답과 로봇 world model을 6차원 wrench 인터페이스로 implicit coupling 하는 방법임. MuJoCo zero-shot 조합 안정성만 보고하고 정량과 비교가 초록에 없음. 실험 증거 약함.</td></tr>
<tr><td>199</td><td><a href='https://arxiv.org/abs/2612.06785'>Visual Autoregressive Modeling Through Online Multi-Scale Preference Optimization for Low-Level Image Perception</a></td><td>30</td><td>4</td><td>CV</td><td>VAR 모델에 multi-scale DINOv2 조건과 online 다중 스케일 DPO를 적용해 depth, normal, canny를 한 모델로 예측하는 Perception-VAR임. 로봇 인지를 내세우지만 실로봇 검증이 초록에 없고 기존 autoregressive 방법 대비 개선 수준임</td></tr>
<tr><td>200</td><td><a href='https://arxiv.org/abs/2612.07930'>Spectral-Aware Multi-Object Tracking in Harsh Aerial Perception Domains</a></td><td>30</td><td>4</td><td>CV</td><td>항공 수중 환경 multi-object tracking에 spectral 정보 활용, 도메인 특화임</td></tr>
<tr><td>201</td><td><a href='https://arxiv.org/abs/2612.06821'>Formal Verification of Neural ODE for Safety Evaluation in Autonomous Vehicles</a></td><td>30</td><td>4</td><td>LG</td><td>자율주행 neural ODE 형식 검증, 안전성 관련이나 로봇 학습 직접성 약함</td></tr>
<tr><td>202</td><td><a href='https://arxiv.org/abs/2612.07583'>Self-Adaptive Online Continual Learning with Certified Timeliness on Embedded GPUs</a></td><td>30</td><td>4</td><td>LG</td><td>임베디드 GPU에서 online continual learning 학습과 추론을 함께 돌리며 추론 지연 보증을 주는 AOCL 런타임임. Jetson에서 학습 처리량 평균 5.15배이고 soft robot 사례가 있으나 시스템 스케줄링 기여임.</td></tr>
<tr><td>203</td><td><a href='https://arxiv.org/abs/2612.07716'>LExUS: LiDAR Outlier Exposure for 3D Unknown Segmentation in Autonomous Driving</a></td><td>30</td><td>3</td><td>3D Vision</td><td>주행 LiDAR unknown 분할 outlier exposure, 도메인 특화임</td></tr>
<tr><td>204</td><td><a href='https://arxiv.org/abs/2612.07348'>Multi-Evidence Attention for Autonomous Driving Planners</a></td><td>30</td><td>3</td><td>Autonomous Driving</td><td>주행 planner용 sigmoid 정규화 attention과 weighted covariance 집계 모듈임. NAVSIM PDMS 90.5로 benchmark 점수 개선 위주이고 incremental임.</td></tr>
<tr><td>205</td><td><a href='https://arxiv.org/abs/2612.06916'>SMORE: Scene Modeling Regularization for Zero-Shot Video Restoration</a></td><td>30</td><td>2</td><td>Video</td><td>프레임이 아니라 장면을 복원하는 zero-shot 비디오 복원 SMORE이며 keyframe을 이미지 생성 모델로 복원한 뒤 NVS 장면으로 전파함. 시간 일관성을 3D 기하로 확보하는 발상은 좋으나 저조도, 초해상 복원 응용이고 로봇과 거리가 있음</td></tr>
<tr><td>206</td><td><a href='https://arxiv.org/abs/2612.06960'>Motion-Language Alignment Without Paired Motion-Text Supervision</a></td><td>30</td><td>2</td><td>Multimodal</td><td>frozen video-language 모델을 통해 motion-text 쌍 없이 motion-language 정렬을 학습하는 KLG임. 라벨 효율은 좋으나 인간 motion retrieval 범위이고 로봇 연결이 약해 낮은 점수임</td></tr>
<tr><td>207</td><td><a href='https://arxiv.org/abs/2612.07039'>Where Sight Ends, Silence Begins: CLEG, an Evidence-Sufficiency Discriminator for Vision-Language Models</a></td><td>30</td><td>2</td><td>Multimodal</td><td>원격탐사 VLM이 가림 때문에 증거가 부족하면 UNKNOWN으로 답을 거부하는 claim-level evidence gating CLEG임. 증거 충분성 판정 아이디어는 failure-aware 관점과 닿으나 재난 원격탐사 한정이고 로봇 적용은 없음</td></tr>
<tr><td>208</td><td><a href='https://arxiv.org/abs/2612.06439'>Flux Learns to Write</a></td><td>30</td><td>1</td><td>Multimodal</td><td>MM-DiT를 block-wise discrete flow matching으로 이해 모델로 바꾸고 X-GRPO 보상을 더한 통합 모델 UniFlux임. 벤치마크 11개 성능 위주의 기여이고 로봇 연결이 없어 낮게 봄</td></tr>
<tr><td>209</td><td><a href='https://arxiv.org/abs/2612.06693'>Learning to Compile Video Corpora for Agentic Analysis</a></td><td>30</td><td>1</td><td>Video</td><td>coding agent가 비디오 코퍼스의 표현, 도구, 전략을 반복 수정해 컴파일하는 VCC를 제안하고 스포츠 5,670시간 벤치 VCI에서 정확도 31.5점 개선을 보임. 학습한 구성이 다른 종목으로 전이됨은 흥미로우나 스포츠 비디오 분석이라 로봇 관련성이 낮음</td></tr>
<tr><td>210</td><td><a href='https://arxiv.org/abs/2612.06811'>Cross-Model Circuit Discovery</a></td><td>30</td><td>1</td><td>LG</td><td>cross-layer transcoder를 층과 모델에 걸쳐 확장해 두 비전 모델의 공유 circuit을 찾고 linear probe를 학습 없이 옮기는 Universal Circuits임. 해석가능성 측면의 신선한 도구이나 로봇과 관련이 약함</td></tr>
<tr><td>211</td><td><a href='https://arxiv.org/abs/2612.07441'>When the Crop View Becomes Privileged: Length-Routed Teachers for High-Resolution Visual Self-Distillation</a></td><td>30</td><td>1</td><td>Multimodal</td><td>고해상도 VLM self-distillation에서 crop view 교사 라우팅, 로봇 연결 약함</td></tr>
<tr><td>212</td><td><a href='https://arxiv.org/abs/2612.07968'>To Keep or to Drop? Quality-Conditional Set Intervention for Multimodal Generation</a></td><td>30</td><td>1</td><td>Multimodal</td><td>source 삭제 counterfactual 질문으로 멀티모달 생성 개입, 로봇 연결 약함</td></tr>
<tr><td>213</td><td><a href='https://arxiv.org/abs/2612.06620'>Safe Tool Calls under Hidden Facts and Uncertain Intent</a></td><td>30</td><td>1</td><td>NLP</td><td>tool call 안전성 이론, 로봇 연결 약함</td></tr>
<tr><td>214</td><td><a href='https://arxiv.org/abs/2612.06690'>Bridging the Gap Between Predictiveness and Steerability on Verifiable Tasks</a></td><td>30</td><td>1</td><td>NLP</td><td>activation steering의 예측성과 조향성 간극 분석임</td></tr>
<tr><td>215</td><td><a href='https://arxiv.org/abs/2612.06757'>Learning at and Beyond the Competence Boundary for On-Policy Post-Training</a></td><td>30</td><td>1</td><td>RL</td><td>on-policy post-training에서 능력 경계 너머 학습, LLM 중심임</td></tr>
<tr><td>216</td><td><a href='https://arxiv.org/abs/2612.07252'>Likelihood Is Not Sample Quality: Correcting Generative Model Scores for Local Entropy across Text, Images, and Proteins</a></td><td>30</td><td>1</td><td>LG</td><td>likelihood가 sample quality와 어긋나는 현상을 local entropy로 보정한 free-energy 점수를 제안하고 이미지·텍스트·단백질에서 샘플 선택이 좋아짐을 보임. 생성모델 일반 도구이나 로봇 직접 연결은 약함.</td></tr>
<tr><td>217</td><td><a href='https://arxiv.org/abs/2612.06556'>What Does Cross-Source On-Policy Distillation Transfer?</a></td><td>30</td><td>1</td><td>NLP</td><td>cross-source on-policy distillation이 prompt 출처별로 무엇을 전이하는지 Qwen3와 Gemma 3로 분석함. 파라미터 업데이트가 거의 직교한다는 관찰이 흥미롭지만 LLM 후학습 분석이고 로봇과 무관함.</td></tr>
<tr><td>218</td><td><a href='https://arxiv.org/abs/2612.07445'>Repo2Reproduce: An Agentic System Guided by Skills and Tools for Reproducing ML Research on AMD ROCm</a></td><td>30</td><td>1</td><td>NLP</td><td>ML 논문 재현을 AMD ROCm 환경에서 skill과 tool로 단계를 강제하는 코딩 에이전트로 자동화함. 프로토콜 이탈과 커널 재작성 실패를 다룬 실용 시스템이나 로봇과 무관하고 엔지니어링 성격이 강함.</td></tr>
<tr><td>219</td><td><a href='https://arxiv.org/abs/2612.06385'>HARNESS-SHIFT: Evidence-Guided Self-Modification of Agent Harnesses Under Workflow Shift</a></td><td>30</td><td>1</td><td>AI</td><td>agent harness를 자기 수정할 때 편집들이 불일치하는 입력에서만 결과를 얻어 합의로 저장하는 HARNESS-SHIFT를 제안함. 시뮬레이션 24개 에피소드 중 19개에서 식별되는 소규모 검증이라 증거가 제한적이며 로봇과 거리가 있음.</td></tr>
<tr><td>220</td><td><a href='https://arxiv.org/abs/2612.07231'>Approximate Bayesian inference with exchangeable distributions for neurosymbolic AI</a></td><td>30</td><td>1</td><td>LG</td><td>FiNS는 exchangeable distribution 기반 근사 Bayesian 추론으로 neurosymbolic 학습을 확장하며 이론적 성질을 다룸. 이론 기여는 있으나 로봇과 거리가 멀고 요약문만으로 영향력 판단이 어려움</td></tr>
<tr><td>221</td><td><a href='https://arxiv.org/abs/2612.07644'>How Much Usable Scientific Knowledge Do Zero-Shot LLMs Bring? A Controlled Evaluation Protocol Applied to Tropical Cyclones</a></td><td>30</td><td>1</td><td>LG</td><td>열대저기압 경로 예측에서 zero-shot LLM이 도구 출력 위에 추가하는 기술이 없고 안전은 bounded contract에서 나온다는 통제 평가 프로토콜 연구임. 부정적 결과가 명확하나 도메인이 기상이라 로봇과 거리가 멂</td></tr>
<tr><td>222</td><td><a href='https://arxiv.org/abs/2612.07766'>Which Facts Deserve a Second Look? Certificate-Guided Evidence Reinspection for Neuro-Symbolic LLM Reasoning</a></td><td>30</td><td>1</td><td>NLP</td><td>AGER는 Boolean 규칙의 subset-minimal certificate로 결정에 영향을 주는 사실만 원문에서 다시 확인함. 법률 과제 5개에서 정확도가 1.1-12.8점 오르고 토큰은 6-8% 적게 씀. 아이디어는 깔끔하나 소형 모델 법률 추론이라 로봇과 무관함</td></tr>
<tr><td>223</td><td><a href='https://arxiv.org/abs/2612.06454'>Judging chains of thought before they end</a></td><td>30</td><td>0</td><td>NLP</td><td>chain of thought 종료 시점 판단임</td></tr>
<tr><td>224</td><td><a href='https://arxiv.org/abs/2612.07332'>What&#x27;s in a Name? How Placeholder Entities Inflate Measured Privacy in Language Models</a></td><td>30</td><td>0</td><td>NLP</td><td>프라이버시 benchmark에서 실명을 Person A 같은 placeholder로 바꾸면 측정된 privacy가 부풀려짐을 240개 시나리오로 보임. 로봇과 무관하나 benchmark 설계의 숨은 변수를 밝힌 점은 평가 방법론으로 유익함.</td></tr>
<tr><td>225</td><td><a href='https://arxiv.org/abs/2612.06435'>Exploiting Learned Routing Patterns for Efficient Mixture-of-Experts Inference</a></td><td>30</td><td>0</td><td>AI</td><td>MoE 추론에서 지속적으로 hot한 expert를 EWMA로 추적해 메모리 예산 안에서 복제하는 ExpertScaler 런타임 정책임. 모델을 바꾸지 않는 간단한 시스템 최적화로 효율 추론 기여는 있으나 로봇과 무관하고 증분적임.</td></tr>
<tr><td>226</td><td><a href='https://arxiv.org/abs/2612.06496'>What a Model Evaluation Score Hides: Auditable Evidence from a Political-Questionnaire Study of Large Language Models</a></td><td>30</td><td>0</td><td>AI</td><td>정치 성향 설문 59문항으로 LLM 7종의 중간값 응답 편향과 언어, 제시 방식에 따른 점수 변동을 보이며 단일 평가 점수가 숨기는 것을 드러냄. 평가 감사 관점은 좋으나 사례 하나이고 로봇과 무관함.</td></tr>
<tr><td>227</td><td><a href='https://arxiv.org/abs/2612.07023'>Assess, Then Answer: Limiting Over-Refusal in Multilingual Safety Self-Distillation</a></td><td>30</td><td>0</td><td>NLP</td><td>다국어 safety self-distillation이 유해 응답은 줄이되 무해 요청 거절을 늘리는 문제를 안전 평가와 응답 생성을 분리한 Assess-Then-Answer로 완화함. 실용적 정렬 개선이나 로봇과 무관하고 기법은 증분적임.</td></tr>
<tr><td>228</td><td><a href='https://arxiv.org/abs/2612.07467'>Lean-Blockchain Agentic Coding: Certifying Existing Python in Lean 4</a></td><td>30</td><td>0</td><td>LG</td><td>Python 3.13 의미론을 Lean 4로 명세하고 증명된 인터프리터 체인을 만들어 41라운드 만에 29배 빠르게 함. 검증된 agentic coding이라는 발상은 있으나 로봇과 무관하고 범위가 CPython 일부 프로그램에 한정됨</td></tr>
<tr><td>229</td><td><a href='https://arxiv.org/abs/2612.06759'>Mitigating the Fairness Steering Tax by Complementing Prompting with Adaptive Activation Steering</a></td><td>29</td><td>0</td><td>AI</td><td>fairness prompt가 유발하는 과교정(steering tax)을 선형 detector와 adaptive activation steering으로 완화하는 PRISM을 제안함. prompting과 representation steering의 결합은 합리적이나 fairness 한정의 작은 module이고 로봇과 무관함.</td></tr>
<tr><td>230</td><td><a href='https://arxiv.org/abs/2612.06509'>OmniSVIn: Omnidirectional Underwater Visual-Inertial SLAM</a></td><td>28</td><td>5</td><td>3D Vision</td><td>양방향 어안 카메라로 360도 수중 VI-SLAM을 처음 구현하고 동굴·난파선 데이터셋을 공개함. 시스템과 데이터 기여는 있으나 전통 SLAM 공학이고 학습·조작과 거리 있음.</td></tr>
<tr><td>231</td><td><a href='https://arxiv.org/abs/2612.06585'>Low-Cost Laser-Line Sensing for small-Obstacle Detection and metric Localization on mobile Robots</a></td><td>28</td><td>4</td><td>Embodied AI</td><td>컬러 카메라와 라인 레이저로 산업 바닥의 0.8mm 장애물을 찾고 위치를 재는 저가 센서 헤드임. 전처리로 이미지 오류율이 34.9%와 55.4%에서 12.0%로 줄었으나 고전적 비전 기법이고 테스트 이미지 83장 규모라 낮음</td></tr>
<tr><td>232</td><td><a href='https://arxiv.org/abs/2612.06530'>FRED: Refining Coarse Features for Dense Feature Upsampling without Dense Feature Targets</a></td><td>28</td><td>2</td><td>CV</td><td>partial observation에 맞춘 supervision과 token refiner로 VFM feature upsampling을 개선하는 FRED임. DAVIS에서 J&amp;F 8.75 상승 등 성능은 뚜렷하나 dense prediction 부품 개선이라 로봇 영향은 작음</td></tr>
<tr><td>233</td><td><a href='https://arxiv.org/abs/2612.06803'>Learning Variable Length Visual Tokens for Efficient Vision Language Models</a></td><td>28</td><td>1</td><td>Multimodal</td><td>경계 예측기로 이미지 token을 가변 길이로 묶는 VLVLM이며 4배 압축에서 text-rich 벤치 성능 89%를 유지함(고정 pooling 87%). 효율 추론 기법이나 차이가 작고 문서 이미지 중심이라 로봇 연결이 약함</td></tr>
<tr><td>234</td><td><a href='https://arxiv.org/abs/2612.07412'>REVE: Region-Aware Velocity Extrapolation for Accelerated Image Editing</a></td><td>28</td><td>1</td><td>Generative</td><td>image editing 추론 가속 training-free 기법, efficient inference이나 incremental함</td></tr>
<tr><td>235</td><td><a href='https://arxiv.org/abs/2612.06444'>When Continuous Latent Reasoning Fails: A Controlled Study of Representation Collapse</a></td><td>28</td><td>1</td><td>NLP</td><td>continuous latent reasoning의 collapse를 GPT-2와 합성 산술로 통제 실험함. 모든 latent에 loss가 필요하다는 발견이나 소규모 합성 설정이라 일반성 약하고 로봇과 무관함.</td></tr>
<tr><td>236</td><td><a href='https://arxiv.org/abs/2612.06564'>Bayesian Models for Clinical Decisions over Multi-Modal Data in Oncology</a></td><td>28</td><td>1</td><td>AI</td><td>modality별 foundation model을 연결한 작은 Bayesian network BRYCE를 MedGemma와 종양학 치료 결정 2건에서 비교함. 소형 확률 모델이 LLM에 견줄 수 있다는 점은 흥미로우나 의료 응용의 좁은 비교이고 로봇과 무관함.</td></tr>
<tr><td>237</td><td><a href='https://arxiv.org/abs/2612.06945'>AgentMixerBench: Characterizing Privacy-Utility Tradeoffs in Open-Ended Multi-Agent Ecosystems</a></td><td>28</td><td>1</td><td>AI</td><td>서로 다른 사람을 대리하는 agent들이 기회를 발견하려고 사적 정보를 먼저 공개해야 하는 privacy와 utility 교환을 mixer 시뮬레이션 benchmark로 측정함. 설정은 새로우나 대화형 agent 평가 자원이고 로봇과 무관함.</td></tr>
<tr><td>238</td><td><a href='https://arxiv.org/abs/2612.07139'>Are Time Series Foundation Models Ready for Real-World Deployment? A Benchmark of Real-World Laws, Paths and Events</a></td><td>28</td><td>1</td><td>LG</td><td>시계열 foundation model을 법칙 준수, sample path 현실성, 이벤트 판정으로 평가하는 UseCast benchmark임. WQL이 절반이어도 실제 사용 성공률은 seasonal naive 수준이라는 지적은 유용하나 로봇과 거리가 멀고 benchmark 논문이라 점수 낮음</td></tr>
<tr><td>239</td><td><a href='https://arxiv.org/abs/2612.06332'>CORE-DRAFT: Cost-Reward Modeling for Draft Length Routing in Batched Speculative Decoding</a></td><td>28</td><td>0</td><td>NLP</td><td>배치 speculative decoding draft 길이 라우팅임</td></tr>
<tr><td>240</td><td><a href='https://arxiv.org/abs/2612.06917'>RSR-Edit: Suppressing Contextual Knowledge Rollback via Stage-Specific Refinement</a></td><td>28</td><td>0</td><td>NLP</td><td>지식 편집 후 문맥 때문에 옛 사실로 돌아가는 rollback을 3단계 경로로 분석하고 단계별 목적으로 억제함. 기법적 개선이고 로봇과 무관함.</td></tr>
<tr><td>241</td><td><a href='https://arxiv.org/abs/2612.07431'>On the Limits of Synthetic Compositionality Benchmarks for Morphological Generalization</a></td><td>28</td><td>0</td><td>NLP</td><td>에스토니아어와 스웨덴어 코퍼스에서 morpheme 단위 compositional generalization benchmark를 만들고 기존 합성 benchmark 제작법의 한계를 보임. 언어학적으로 의미 있으나 로봇과 무관한 평가 자원임.</td></tr>
<tr><td>242</td><td><a href='https://arxiv.org/abs/2612.07127'>LAMP: Learning Agentic Multidimensional Planning for Image Editing</a></td><td>27</td><td>1</td><td>Generative</td><td>image editing에서 evaluator 피드백을 구조화된 문제와 후보 action으로 바꾸고 action 조건 predictor로 부작용을 예측해 롤백하는 LAMP임. 저자가 밝힌 대로 predictor의 Spearman이 0.271로 낮고 zero-change 대비 MAE 이점이 작아 증거가 약함. 광고 이미지 한정임</td></tr>
<tr><td>243</td><td><a href='https://arxiv.org/abs/2612.06387'>Unlabeled Prompt Optimization Through Multi-Agent Clustering of Execution Trajectories</a></td><td>27</td><td>1</td><td>AI</td><td>라벨 없이 실행 trajectory를 multi-agent로 clustering해 prompt를 최적화하는 meta-prompting 변형임. 라벨 의존을 줄인 점은 실용적이나 기존 prompt 최적화의 연장이라 novelty가 낮음.</td></tr>
<tr><td>244</td><td><a href='https://arxiv.org/abs/2612.07510'>InterLat: Editable and Composable Reasoning Workspaces with Dependency-Driven Local Re-execution</a></td><td>27</td><td>1</td><td>LG</td><td>InterLat은 추론 상태를 의존 그래프 노드로 저장해 수정 시 하위 노드만 재실행함. 산술은 어떤 표현이든 정확해서 모델이 필요 없다고 저자도 밝혀 기여가 symbolic executor에 가까워 결과 의미가 제한적임</td></tr>
<tr><td>245</td><td><a href='https://arxiv.org/abs/2612.07718'>The Style of Thinking: Linguistic Fingerprints of Reasoning Traces</a></td><td>27</td><td>0</td><td>NLP</td><td>thinking LLM 7종의 reasoning trace에서 형태통사 특징을 뽑아 언어적 지문을 비교하고 성공 trace와 실패 trace의 차이를 분석함. 기술적 분석에 그치고 방법 novelty와 로봇 관련성이 낮음.</td></tr>
<tr><td>246</td><td><a href='https://arxiv.org/abs/2612.06528'>Learning to Catch a Rocket Booster with Residual Reinforcement Learning</a></td><td>26</td><td>5</td><td>RL</td><td>로켓 부스터 포획을 residual PPO로 풀어 controller 단독 57.9%를 65.2%로 올림. 결정 주기를 10Hz로 낮춘 것이 핵심이고 잡음 없는 시뮬레이션만이라 일반성이 낮음.</td></tr>
<tr><td>247</td><td><a href='https://arxiv.org/abs/2612.06674'>PhyMulti3D: Physics-Guided Multimodal 3D Reconstruction via Explicit Radar-Camera Geometric Association</a></td><td>26</td><td>3</td><td>3D Vision</td><td>단일 이미지와 희소 radar/LiDAR로 학습 없이 기하 prior와 Gaussian process로 dense depth를 만드는 PhyMulti3D임. 일부 baseline 대비 MAE가 줄고 NVS도 개선되나 자율주행 데이터 50장면 평가라 범위가 좁음</td></tr>
<tr><td>248</td><td><a href='https://arxiv.org/abs/2612.06828'>Minding in 360$^\circ$: Perceiving and Predicting Beyond the 2D Plane for Omni-Scene Understanding</a></td><td>26</td><td>3</td><td>Multimodal</td><td>파노라마 MLLM에 3D와 2D 이중 인코더와 target 지향 latent prediction을 더한 Minding360임. PanoSpace-Bench에서 평균 10.1점 오르나 벤치 중심의 구조 추가이고 embodied 활용 검증은 없음</td></tr>
<tr><td>249</td><td><a href='https://arxiv.org/abs/2612.06606'>Sat360: Mask-Guided Text Alignment for Satellite Images</a></td><td>26</td><td>2</td><td>CV</td><td>street-view panorama의 방향별 crop과 위성 이미지 방향 mask를 맞춰 라벨 없이 세밀한 cross-view 정렬을 학습하는 Sat360임. 방향 검색과 open-vocabulary 분할이 가능하나 지리 공간 응용이고 개선이 점증적임</td></tr>
<tr><td>250</td><td><a href='https://arxiv.org/abs/2612.06584'>Cross-Modal Repair: Words Alone Reduce Measured Misalignment on Images in a Vision-Language Model</a></td><td>26</td><td>1</td><td>Multimodal</td><td>misalignment LoRA가 입힌 VLM을 이미지 없는 텍스트 설명만으로도 26-33%에서 0.2-0.5%로 복구할 수 있음을 보임. 무관한 텍스트도 격차 대부분을 지우고 재학습 시 25 step 만에 되돌아와 안전성 분석으로는 흥미로우나 모델 1개, 과제 1개이고 로봇과 무관함</td></tr>
<tr><td>251</td><td><a href='https://arxiv.org/abs/2612.06724'>AIX: Accessibility Tree-Based User Intent Extraction from Mobile UI Trajectories</a></td><td>26</td><td>1</td><td>AI</td><td>스크린샷 대신 accessibility tree에서 의미 영역을 뽑아 모바일 UI 궤적의 사용자 의도를 추출하는 경량 2단계 틀 AIX임. 온디바이스 비용을 줄인 실용 개선이나 UI 의도 추출에 한정된 증분적 기여임.</td></tr>
<tr><td>252</td><td><a href='https://arxiv.org/abs/2612.06954'>Signals of Need: Evaluating LLM Agent Recognition and Adaptation to Vulnerability-Related Signals</a></td><td>26</td><td>1</td><td>AI</td><td>접근성, 소통 장벽, 안전 위험 등 취약성 신호를 LLM agent가 알아채고 대응하는지 10개 범주의 다중 턴 시나리오로 평가함. 평가 틀 기여이고 task 완수 위주 기존 평가를 보완하나 로봇과 거리가 멂.</td></tr>
<tr><td>253</td><td><a href='https://arxiv.org/abs/2612.07908'>AI Agents Can Self-Govern</a></td><td>26</td><td>1</td><td>LG</td><td>Ostrom 틀로 agent swarm 거버넌스를 설계해 형식 증명 swarm이 부정 증명을 철회하고 위반자를 추방하게 함. 문제 설정은 흥미로우나 시연 규모가 작고 정량 근거가 초록에 없으며 로봇과 무관함</td></tr>
<tr><td>254</td><td><a href='https://arxiv.org/abs/2612.07254'>Characterizing the Aesthetic Defaults of Generative Image Models</a></td><td>26</td><td>0</td><td>Generative</td><td>CLIP 임베딩 위 sparse autoencoder로 약 800개 미적 개념 profile을 만들어 26개 T2I 생성기의 기본 미감을 비교함. 해석 도구로는 참신하나 로봇과 무관한 분석 연구임</td></tr>
<tr><td>255</td><td><a href='https://arxiv.org/abs/2612.06498'>Beyond Translation: Testing When Culturally Adapted Bias and Toxicity Benchmarks Remain Comparable</a></td><td>26</td><td>0</td><td>NLP</td><td>편향과 독성 benchmark의 문화 적응판 비교 가능성을 DIF 기반 AVP로 검사함. BBQ 63.1%에서 DIF가 검출되는 등 측정 타당성 지적은 의미 있으나 로봇과 무관함.</td></tr>
<tr><td>256</td><td><a href='https://arxiv.org/abs/2612.07476'>FlexPT: Learning Flexible Poin Transformers with FlexBuckets</a></td><td>25</td><td>2</td><td>3D Vision</td><td>point transformer의 가변 그룹 설계, 구조 개선 수준임</td></tr>
<tr><td>257</td><td><a href='https://arxiv.org/abs/2612.06909'>Surrogate Loss Gradient Descent in Variational Inequalities with Linear Approximation</a></td><td>25</td><td>2</td><td>RL</td><td>RL용 surrogate loss variational inequality 이론, 로봇 직접성 약함</td></tr>
<tr><td>258</td><td><a href='https://arxiv.org/abs/2612.07641'>VDSG: Towards Comprehensive Dense Video Caption Evaluation for Vision-Language Models via Video Directed Scene Graphs</a></td><td>25</td><td>1</td><td>Video</td><td>dense video caption 평가용 scene graph metric임</td></tr>
<tr><td>259</td><td><a href='https://arxiv.org/abs/2612.07648'>Where Did the Stability-Plasticity Dilemma Go? Rethinking Continual CLIP Benchmarks</a></td><td>25</td><td>0</td><td>CV</td><td>continual CLIP benchmark 재검토, 평가 분석 위주임</td></tr>
<tr><td>260</td><td><a href='https://arxiv.org/abs/2612.06600'>Coordination or Conditioning? What Parallel Decoding Loses in Diffusion Language Models</a></td><td>25</td><td>0</td><td>NLP</td><td>diffusion LM 병렬 디코딩 손실 분석임</td></tr>
<tr><td>261</td><td><a href='https://arxiv.org/abs/2612.07618'>Transition-Regularized Unit Attention: Goal-Conditioned Selection for Multi-Step Reasoning over Text</a></td><td>25</td><td>0</td><td>NLP</td><td>텍스트 다단계 추론에서 unit 선택 attention에 전이 정규화를 거는 TRUA를 제안함. attention regularizer 추가 수준의 module이고 로봇과 무관해 낮게 봄.</td></tr>
<tr><td>262</td><td><a href='https://arxiv.org/abs/2612.06341'>OwnPI: Your Own Principal Investigator</a></td><td>25</td><td>0</td><td>AI</td><td>신경과학 분야에서 질문부터 논문 원고까지 단계별 produce-review 순환으로 수행하는 연구 에이전트 OwnPI 시스템 소개임. 범용 에이전트 파이프라인 조합이고 로봇과 무관하며 평가 증거도 abstract에서 약함.</td></tr>
<tr><td>263</td><td><a href='https://arxiv.org/abs/2612.06581'>AGI-Coop: A Real-World Air-Ground-Infrastructure Cooperative Perception Dataset</a></td><td>24</td><td>3</td><td>CV</td><td>차량 2대, 노변 장치, UAV 2대로 모은 실제 협력 인지 데이터셋 AGI-Coop이며 54K 프레임에 3D box 3.6M개를 담음. 데이터셋 기여이고 새로운 방법이 없으며 자율주행 인지에 한정됨</td></tr>
<tr><td>264</td><td><a href='https://arxiv.org/abs/2612.07141'>PRG-GDRNet: Physics- and Reliability-Guided Monocular Spacecraft 6D Pose Estimation across Hardware-in-the-Loop Domain Gaps</a></td><td>24</td><td>3</td><td>3D Vision</td><td>우주선 단안 6D pose 추정에서 조명 불변 구조 module, 신뢰도 head, reprojection self-consistency 손실로 hardware-in-the-loop 도메인 격차를 줄이는 PRG-GDRNet임. SPEED+ 오차 0.6013에서 0.5052로 내려가나 위성 도메인 특화 module 추가 수준이고 알려진 3D 모델에 의존함</td></tr>
<tr><td>265</td><td><a href='https://arxiv.org/abs/2612.07807'>Dynamic Ergodic Sampling for Reconstructing Pollutant Plumes in Unknown Marine Currents</a></td><td>24</td><td>3</td><td>Active Perception</td><td>수중 로봇이 미지의 해류에서 ergodic 제어로 오염 plume을 추정함. 분산 감소량 기반 가치로 시뮬레이션 90회에서 greedy 대비 오차 20.6% 낮음. 환경 모니터링 특화이고 시뮬레이션만 보임.</td></tr>
<tr><td>266</td><td><a href='https://arxiv.org/abs/2612.07568'>Theory of Adaptation and Retention</a></td><td>24</td><td>2</td><td>LG</td><td>선형 모델에서 fine-tuning의 adaptation과 retention 사이 tradeoff와 MMSE 하한을 이론으로 규명함. continual adaptation 이해에 참고되나 선형 설정이라 실제 모델 검증이 없음.</td></tr>
<tr><td>267</td><td><a href='https://arxiv.org/abs/2612.07642'>Logarithmic Interventions Suffice for Nonlinear Causal Representation Learning</a></td><td>24</td><td>2</td><td>LG</td><td>쌍 개입 데이터로 비선형 causal representation의 DAG를 식별하고 필요한 환경 수가 log2(d+1)임을 증명함. 이론 기여는 분명하나 순수 identifiability 결과이고 로봇 검증이 없음.</td></tr>
<tr><td>268</td><td><a href='https://arxiv.org/abs/2612.06477'>Mimicking Human Solving Techniques for the Rubik&#x27;s Cube</a></td><td>24</td><td>2</td><td>AI</td><td>사람의 루빅스 큐브 풀이 기록으로 신경망 Kybos를 학습해 사람과 비슷한 길이와 면 패턴의 풀이를 만듦. 98.13% 해결이나 사람 모방이 목적이라 최단 경로 대비 의미가 작고 manipulation과 직접 관계도 없음.</td></tr>
<tr><td>269</td><td><a href='https://arxiv.org/abs/2612.06572'>Pair-Decoupled Rotary Position Embeddings: Resolving Cross-Image Phase Collisions and 2D Collapse in Vision-Language Models</a></td><td>24</td><td>1</td><td>Multimodal</td><td>multi-image VLM의 RoPE에서 이미지 간 위상 충돌을 줄이는 PD-RoPE와 Triton 커널을 제안함. 위치 인코딩 개선이 목적이며 워크숍 논문이고 로봇 연결이 약해 낮게 봄</td></tr>
<tr><td>270</td><td><a href='https://arxiv.org/abs/2612.06603'>When We Don&#x27;t See the Same Picture: Aligning Agents with Divergent Visual Spaces</a></td><td>24</td><td>1</td><td>RL</td><td>시각 장애를 모사한 왜곡 이미지 reference game에서 SFT, DPO, KTO, GRPO로 에이전트 정렬을 비교함. DPO가 오프라인에서 우수하다는 결과이나 워크숍 수준의 체계 비교이고 로봇과 거리가 있음</td></tr>
<tr><td>271</td><td><a href='https://arxiv.org/abs/2612.06875'>Unifying Expert Distillation for Multimodal Understanding and Generation</a></td><td>24</td><td>1</td><td>Multimodal</td><td>이해, 생성, 편집 teacher를 on-policy 방식으로 한 통합 모델 BAGEL에 증류하는 IRIS-OPD임. 22개 벤치에서 평균 개선이나 통합 모델 학습 레시피이고 로봇 관련성이 낮음</td></tr>
<tr><td>272</td><td><a href='https://arxiv.org/abs/2612.07984'>Predicting Final Model Behavior with Function Coordinates is Feasible</a></td><td>24</td><td>1</td><td>CV</td><td>학습 초반 20% 궤적에서 CLIP 최종 예측 분포를 function coordinate로 예측하는 문제를 새로 정의하고 1,061개 run으로 검증함. 문제 설정은 새로우나 사전학습 비용 예측 용도이고 로봇과는 멀음.</td></tr>
<tr><td>273</td><td><a href='https://arxiv.org/abs/2612.06456'>Evidential Graph Reasoning for LLM Factuality: A Belief-Function Fusion of Retrieved Triples</a></td><td>24</td><td>1</td><td>NLP</td><td>지식 그래프 triple에 Dempster-Shafer 융합을 적용한 claim verification임. 신호 방향이 있을 때만 이득이라는 경계 분석이 있으나 기여가 제한적이고 로봇과 무관함.</td></tr>
<tr><td>274</td><td><a href='https://arxiv.org/abs/2612.07271'>MobileWorld-Safety: Benchmarking Safe and Compliant Mobile-Use Agents</a></td><td>24</td><td>1</td><td>Multimodal</td><td>모바일 GUI agent의 안전성, 앱 규칙 준수, 자율성을 180개 과제로 재는 MobileWorld-Safety benchmark임. 가벼운 Action Guardrail로 46.7%에서 63.3%로 올렸으나 로봇과 무관하고 benchmark 성격임</td></tr>
<tr><td>275</td><td><a href='https://arxiv.org/abs/2612.07057'>Whispers of the One Ring: Backdooring LLMs through Hidden Token Distributions</a></td><td>24</td><td>0</td><td>NLP</td><td>숨은 token 분포를 trigger로 쓰는 LLM backdoor WHISPER이고 공격 성공 최대 100%임. 보안 공격 방법이고 로봇과 무관함.</td></tr>
<tr><td>276</td><td><a href='https://arxiv.org/abs/2612.07874'>General-purpose language models predict variant effects across molecular systems</a></td><td>24</td><td>0</td><td>LG</td><td>범용 언어모델이 zero-shot, few-shot으로 변이 효과를 예측해 특화 생물 모델과 비슷하거나 앞선다는 benchmark 연구임. 초록에 수치가 없어 강도를 확인할 수 없고 로봇과 무관함</td></tr>
<tr><td>277</td><td><a href='https://arxiv.org/abs/2612.07356'>Launch Adapter Ring Detection and Pose Estimation for Robotic Grasping of In-Orbit Targets</a></td><td>22</td><td>4</td><td>3D Vision</td><td>위성 launch adapter ring을 YOLO와 타원 fitting으로 검출하고 pose를 추정하는 고전 비전 파이프라인임. 실험실 데이터 검증과 반사 취약성을 인정하며 novelty 낮음.</td></tr>
<tr><td>278</td><td><a href='https://arxiv.org/abs/2612.07108'>Human Motion Tracking with a Kinematic Parameterization of Extremal Contours</a></td><td>22</td><td>3</td><td>3D Vision</td><td>다중 카메라 영상에서 곡면 primitive의 extremal contour 속도를 joint 각속도와 연결하는 kinematic 모델과 chamfer distance 기반 연속 최적화로 인체 motion을 추적함. 기하학적으로 엄밀하나 고전적 방법이고 대규모 평가 정보가 없으며 학습 기반 로봇 연구와 거리가 있음</td></tr>
<tr><td>279</td><td><a href='https://arxiv.org/abs/2612.06663'>On Panorama Generation with Pose-Conditioned Diffusion Models</a></td><td>22</td><td>2</td><td>Generative</td><td>pose-conditioned diffusion 모델 4종을 비교해 SEVA를 골라 360도 panorama 생성기로 쓰고 SUN360 FID 21.1 대 27.4를 얻음. 기존 모델의 재활용과 비교 연구라 새로움이 작고 로봇 연결도 약함</td></tr>
<tr><td>280</td><td><a href='https://arxiv.org/abs/2612.07216'>Harness-AD: A Plug-and-Play Evidence Verification Framework for Frozen Anomaly Detectors under Continual Appearance Drift</a></td><td>22</td><td>2</td><td>CV</td><td>frozen 산업 이상 탐지기의 예측을 repair 개입과 matched control로 검증하고 수락, 추가 증거 요청, 기권 중 고르는 Harness-AD임. 검증과 기권 구조는 failure-aware 관점과 비슷하나 MTD 공정 이상 탐지 한정임</td></tr>
<tr><td>281</td><td><a href='https://arxiv.org/abs/2612.07248'>Tracing What LoRA Learns in Continual Biomedical Vision-Language Adaptation</a></td><td>22</td><td>2</td><td>LG</td><td>continual 의료 VLM 적응에서 과거 activation과 그 LoRA residual을 짝지어 기억하는 LoRA Residual Memory임. 고정 크기 LoRA로 forgetting을 줄이는 아이디어는 continual learning 일반에 의미가 있으나 생의학 VLM benchmark 한정임</td></tr>
<tr><td>282</td><td><a href='https://arxiv.org/abs/2612.07834'>PhysioBind: Multimodal Alignment and Generation of 3D Keypoints Sequence, IMU, EMG, and Text with Explainable AI Support</a></td><td>22</td><td>2</td><td>Multimodal</td><td>3D keypoint, IMU, EMG, 텍스트 네 모달리티를 공유 임베딩에 정렬하고 짝 없는 학습으로 생성함. 인간 동작 이해에 쓸 수 있으나 로봇 제어와 직접 연결이 약하고 기여가 응용 중심임.</td></tr>
<tr><td>283</td><td><a href='https://arxiv.org/abs/2612.06508'>CanvasDrift: Ultra-High-Resolution Generation with Few-Step Diffusion Models via Cross-Scale Self-Verification</a></td><td>22</td><td>1</td><td>Generative</td><td>few-step diffusion 모델에서 학습 없이 coarse와 local 예측의 불일치를 자기 검증해 4K 이미지를 만드는 CanvasDrift임. 화질 개선 기법이라 로봇 관련성이 없어 낮게 봄</td></tr>
<tr><td>284</td><td><a href='https://arxiv.org/abs/2612.06651'>Generalist VLMs Are (Almost) Natural Earth Observers</a></td><td>22</td><td>1</td><td>Multimodal</td><td>비RGB 밴드를 3채널 이미지로 렌더링해 일반 VLM에 LoRA만 하면 전용 지구관측 모델과 맞먹는다는 통제 분석임. 단순하고 설득력 있으나 원격탐사 도메인이라 로봇 연결이 없음</td></tr>
<tr><td>285</td><td><a href='https://arxiv.org/abs/2612.06761'>Keeping the Image in Focus: Mitigating Visual Forgetting in LVLMs with Floating Visual Position Embeddings</a></td><td>22</td><td>1</td><td>Multimodal</td><td>디코딩 단계마다 visual token의 위치를 현재 query와 거리가 일정하게 재정렬하는 학습 없는 FVPE로 시각 환각을 줄임. 단순 plug-and-play 기법으로 증분적임</td></tr>
<tr><td>286</td><td><a href='https://arxiv.org/abs/2612.06770'>AffineUp: Rethinking Feature Upsampling through Supervision and Representation</a></td><td>22</td><td>1</td><td>CV</td><td>hybrid 참조 supervision과 positive/negative attention branch의 bounded affine head로 feature upsampling의 convex hull 한계를 푸는 AffineUp임. segmentation, depth, correspondence가 일관되게 오르나 dense prediction 부품 개선임</td></tr>
<tr><td>287</td><td><a href='https://arxiv.org/abs/2612.06778'>Beyond Text Anchors: Learning Discriminative Visual Details for Domain-Generalized Class-Incremental Learning</a></td><td>22</td><td>1</td><td>CV</td><td>VLM 기반 class-incremental learning에서 domain-generalization forgetting을 재는 벤치마크와 text-anchor prior를 억제하는 TPSDA를 제안함. continual learning 주제이나 분류 설정이고 개선이 점증적임</td></tr>
<tr><td>288</td><td><a href='https://arxiv.org/abs/2612.06925'>OmniStage: Directable Video Generation by Routing Unaligned Appearance References to Coarse 3D Geometry</a></td><td>22</td><td>1</td><td>Generative</td><td>정렬되지 않은 appearance reference를 coarse 3D 기하의 instance에 routing해 카메라와 모션 제어 비디오를 생성하는 OmniStage임. 콘텐츠 제작용 제어 생성이고 로봇과 무관함</td></tr>
<tr><td>289</td><td><a href='https://arxiv.org/abs/2612.07256'>SpoTTA: Precise Event Spotting Through Practical Test-Time Adaptation</a></td><td>22</td><td>1</td><td>Video</td><td>축구 중계 영상 이벤트 포착에서 신뢰도 게이트 memory bank와 BN tether로 test-time adaptation을 하는 SpoTTA임. tight mAP가 48.03에서 52.02로 오르는 소폭 개선이고 스포츠 영상 한정임</td></tr>
<tr><td>290</td><td><a href='https://arxiv.org/abs/2612.06733'>Qu-LoRA: Discovering and Overcoming the Frozen-Adapter Bottleneck in LoRA-Based Continual Learning</a></td><td>22</td><td>1</td><td>LG</td><td>LoRA continual learning frozen adapter 병목 해결, 일반 CL임</td></tr>
<tr><td>291</td><td><a href='https://arxiv.org/abs/2612.06851'>Asynchronous Agentic Poisoning</a></td><td>22</td><td>1</td><td>NLP</td><td>agent memory 오염 공격, memory 보안 측면이나 로봇 아님</td></tr>
<tr><td>292</td><td><a href='https://arxiv.org/abs/2612.07110'>Critical Batch Size for LLM Policy Optimization</a></td><td>22</td><td>1</td><td>LG</td><td>GRPO 정책 최적화의 critical batch size를 gradient noise 분해로 분석하고 prompt 수 확대가 generation 수 확대보다 큰 batch까지 효율적임을 보임. 이해에는 도움되나 LLM 후처리 분석이라 로봇 연결 약함.</td></tr>
<tr><td>293</td><td><a href='https://arxiv.org/abs/2612.07574'>Contradictions Live in Cohomology</a></td><td>22</td><td>1</td><td>LG</td><td>cellular sheaf 위 harmonic equilibrium으로 관계 추론과 모순 검출을 하는 HSR을 제안함. 짧은 cycle로 학습해 k=20까지 일반화한다고 주장하나 합성 추론 과제 중심이라 로봇과 멀고 검증이 제한적임.</td></tr>
<tr><td>294</td><td><a href='https://arxiv.org/abs/2612.06327'>How Large Language Models Can Autonomously Perform Decision Analysis: Where the Boundary Lies, on a Classical Influence Diagram</a></td><td>22</td><td>1</td><td>AI</td><td>influence diagram 고전 문제 하나에서 LLM 7종이 의사결정 분석을 맡는 한계를 본 사례 연구임. 코드 위임이 낫다는 결론은 직관적이고 단일 문제라 일반화와 novelty가 제한적임.</td></tr>
<tr><td>295</td><td><a href='https://arxiv.org/abs/2612.07372'>Beyond Brute-Force AutoML: An AI-Driven Autonomous Method for Time-Series Model Discovery</a></td><td>22</td><td>1</td><td>LG</td><td>LLM이 predict 함수를 고치고 frozen holdout으로만 채택하는 루프로 M5 WRMSSE를 0.807에서 0.542로 낮춤. 결과는 단일 holdout에 의존한다고 저자도 인정하며 결국 GBM 선택이라 novelty가 작음</td></tr>
<tr><td>296</td><td><a href='https://arxiv.org/abs/2612.07359'>CABLE: Calibrating Cascaded Binary Verification for Zero-Shot Image Classification</a></td><td>22</td><td>0</td><td>Multimodal</td><td>zero-shot 분류의 cascaded verification 보정, incremental함</td></tr>
<tr><td>297</td><td><a href='https://arxiv.org/abs/2612.06971'>Natural in form, artificial in meaning: AI writing at book scale</a></td><td>22</td><td>0</td><td>NLP</td><td>백만 토큰 AI 글과 Gutenberg 책을 비교해 장거리 통계는 모방하나 어휘와 의미 조직은 다름을 보임. 분석 흥미가 있으나 로봇과 무관함.</td></tr>
<tr><td>298</td><td><a href='https://arxiv.org/abs/2612.07400'>Evolutionary In-Context Learning for Classification with Large Language Models</a></td><td>22</td><td>0</td><td>NLP</td><td>진화 알고리즘으로 분류 instruction과 few-shot 예시 선택을 함께 최적화하는 in-context learning 방법임. 기존 prompt 최적화의 변형이고 로봇과 무관해 낮게 봄.</td></tr>
<tr><td>299</td><td><a href='https://arxiv.org/abs/2612.06345'>Language-Mass Precision: A Measure-Theoretic View of Finite Logs and Infinite Model Languages</a></td><td>22</td><td>0</td><td>AI</td><td>process mining에서 모델 언어의 질량 대비 관측 trace 질량으로 precision을 정의한 Language-Mass Precision 측도임. 공리 만족을 보인 이론 기여이나 매우 좁은 분야이고 로봇과 무관함.</td></tr>
<tr><td>300</td><td><a href='https://arxiv.org/abs/2612.06867'>Align-SQL: Aligning Schema and SQL Representations for Small-Model Text2SQL</a></td><td>22</td><td>0</td><td>AI</td><td>소형 모델 Text2SQL에서 schema와 SQL 표현을 정렬해 column 연결 오류와 환각을 줄이는 Align-SQL임. 벤치마크 개선 중심의 증분적 기법이고 로봇과 무관함.</td></tr>
<tr><td>301</td><td><a href='https://arxiv.org/abs/2612.06886'>PTT-Lab: A Platform for Multi-Granularity Personalized Turing Tests</a></td><td>22</td><td>0</td><td>AI</td><td>특정 개인을 LLM이 얼마나 모사하는지 실제 자료와 AI 시뮬레이션을 가리는 블라인드 비교로 평가하는 PTT-Lab 플랫폼임. 사람 중심 평가라는 아이디어는 있으나 초기 도구 소개이고 로봇과 무관함.</td></tr>
<tr><td>302</td><td><a href='https://arxiv.org/abs/2612.06583'>CarlAnomaly: A Large-Scale Multimodal Anomaly Detection Benchmark for Autonomous Driving</a></td><td>20</td><td>3</td><td>CV</td><td>CARLA에서 센서 다종 이상 탐지 벤치마크 CarlAnomaly를 만들고 기존 방법이 일반화하지 못함을 보임. 합성 데이터 벤치마크 논문이라 방법론적 새로움이 작음</td></tr>
<tr><td>303</td><td><a href='https://arxiv.org/abs/2612.07939'>Kinematically Constrained Marching for Optimal Reeds-Shepp Nonholonomic Path Planning on 2-D Cartesian Grids</a></td><td>20</td><td>3</td><td>Planning</td><td>격자에서 Reeds-Shepp 거리를 이산화 없이 해석적 marching으로 계산함. 고전 경로계획 알고리즘 개선이고 비교 수치가 초록에 없음.</td></tr>
<tr><td>304</td><td><a href='https://arxiv.org/abs/2612.06670'>FOCUS: Fixation from Omnidirectional Capture of Unconstrained Subjects</a></td><td>20</td><td>2</td><td>3D Vision</td><td>목표 기반 보정 없이 fixation anchor와 iris 삼각측량으로 multi-view 데이터에 gaze 라벨을 붙이는 FOCUS임. 데이터 주석 도구로는 영리하나 특정 촬영 장비 데이터에 한정되고 로봇과 거리가 멂</td></tr>
<tr><td>305</td><td><a href='https://arxiv.org/abs/2612.07126'>A natural language interface for urban 3DGS scene representations using large language models</a></td><td>20</td><td>2</td><td>3D Vision</td><td>도시 3DGS를 엔티티로 분해하고 LLM agent로 자연어 검색과 가시성, 색 수정을 하는 인터페이스임. 시스템 통합 데모 성격이고 정량 평가가 약해 기여가 작음</td></tr>
<tr><td>306</td><td><a href='https://arxiv.org/abs/2612.06516'>PriVisE-Bench: Benchmarking Human-Grounded Contextual Privacy Reasoning of Vision Language Models over Whole-Scene Images</a></td><td>20</td><td>1</td><td>Multimodal</td><td>장면 이미지의 프라이버시 판단을 사람 기준 추론과 맞춰 보는 벤치마크로 VLM 14개를 평가함. 라벨은 맞춰도 근거가 어긋나는 사례가 32.9%라는 관찰은 있으나 벤치마크 논문이고 로봇과 거리가 멂</td></tr>
<tr><td>307</td><td><a href='https://arxiv.org/abs/2612.06722'>GRAFT: Graph-Propagated Transduction for Training-Free Cross-Domain Few-Shot Segmentation</a></td><td>20</td><td>1</td><td>CV</td><td>query 패치 affinity 그래프 위의 label propagation으로 학습 없이 cross-domain few-shot segmentation을 푸는 GRAFT임. 1-shot 평균 70.97 mIoU로 training-free 최고이나 벤치 성능 개선 위주임</td></tr>
<tr><td>308</td><td><a href='https://arxiv.org/abs/2612.07397'>DeltaSR: Spiking Video Upscaling with Online Alertness Tuning</a></td><td>20</td><td>1</td><td>CV</td><td>spiking 비디오 super-resolution, 효율은 있으나 로봇 연결 약함</td></tr>
<tr><td>309</td><td><a href='https://arxiv.org/abs/2612.06557'>Optimal Regret-Inference Tradeoffs in Bandits: A Geometric Characterization</a></td><td>20</td><td>1</td><td>LG</td><td>bandit regret 추론 trade-off 이론임</td></tr>
<tr><td>310</td><td><a href='https://arxiv.org/abs/2612.07395'>MiniMax Sparse Attention 2: Hardware-Efficient Long-Context Modeling at Frontier Scale</a></td><td>20</td><td>1</td><td>LG</td><td>하드웨어에 맞춰 설계한 sparse attention MSA2로 KV cache 4배 감소와 커널 처리량 4.48~8배를 보고함. 효율 추론 공학 성과가 크나 robotics 문제와 직접 연결 없음.</td></tr>
<tr><td>311</td><td><a href='https://arxiv.org/abs/2612.07327'>PairFlow: Joint Distribution-Guided Dataset Distillation for Image Restoration</a></td><td>20</td><td>0</td><td>CV</td><td>image restoration용 dataset distillation 적용으로 로봇과 거리 멂, 신규성 보통임</td></tr>
<tr><td>312</td><td><a href='https://arxiv.org/abs/2612.06328'>Mixture-of-Chains: Learning Causal Graphs from Human Knowledge</a></td><td>20</td><td>0</td><td>LG</td><td>인간 지식 기반 causal discovery, 로봇과 무관함</td></tr>
<tr><td>313</td><td><a href='https://arxiv.org/abs/2612.06539'>Verbalizable Representations Emerge Before Workspace Functions in Language Models</a></td><td>20</td><td>0</td><td>NLP</td><td>언어 모델 표현 분석임</td></tr>
<tr><td>314</td><td><a href='https://arxiv.org/abs/2612.07046'>TraceDx: Criticality-Weighted Atomic Facts as a Training Signal for Sequential Clinical Diagnosis</a></td><td>20</td><td>0</td><td>NLP</td><td>임상 진단 LLM 학습 신호임</td></tr>
<tr><td>315</td><td><a href='https://arxiv.org/abs/2612.06578'>Embedding Initialization from Pre-trained Language Models: Procrustes-Aligned Embeddings for Improved Training</a></td><td>20</td><td>0</td><td>NLP</td><td>여러 사전학습 모델 임베딩을 Procrustes 정렬해 평균으로 새 LLM embedding을 초기화함. 단일 seed 비교이고 개선이 nominal이라 증거가 약함.</td></tr>
<tr><td>316</td><td><a href='https://arxiv.org/abs/2612.07594'>Surface Similarity Alone Is Insufficient for Simulation Fidelity: Stable Factor Alignment for Mental Health User Simulation</a></td><td>20</td><td>0</td><td>NLP</td><td>정신건강 상담 대화의 사용자 시뮬레이션에서 요인분석으로 안정적인 응답 factor를 뽑아 DPO 선호쌍을 만드는 SFA 방법임. 로봇과 무관하고 도메인 특화 데이터 개선 위주라 낮음.</td></tr>
<tr><td>317</td><td><a href='https://arxiv.org/abs/2612.06494'>Acquiring Formal Temporal-Abstraction and Therapy-Planning Knowledge from Free-Text Clinical Guidelines Using Large Language Models</a></td><td>20</td><td>0</td><td>AI</td><td>자유 텍스트 임상 지침에서 LLM이 구조화 설명을 쓰고 결정적 소프트웨어가 XML 지식으로 변환하는 temporal abstraction 지식 획득 과정을 평가함. 의료 지식공학 응용이고 로봇과 무관함.</td></tr>
<tr><td>318</td><td><a href='https://arxiv.org/abs/2612.06715'>Discovery Net: Aligning Incentives for Open, Cumulative AI Research</a></td><td>20</td><td>0</td><td>AI</td><td>서명된 기여를 append-only ledger로 쌓는 연구 agent용 P2P 연구 그래프 Discovery Net과 pilot 구현을 제시함. 시스템 설계 제안이고 평가가 초기 pilot이라 학술 영향이 불분명하며 로봇과 무관함.</td></tr>
<tr><td>319</td><td><a href='https://arxiv.org/abs/2612.07500'>Three Types of Cost-Aware LLM Routing</a></td><td>20</td><td>0</td><td>LG</td><td>비용 인지 LLM routing을 marginal, individual, aggregate 세 유형으로 분류하고 통합 평가 틀을 제시함. 개념 정리와 8개 방법 비교가 중심이라 새로운 알고리즘이 없고 로봇과 무관함</td></tr>
<tr><td>320</td><td><a href='https://arxiv.org/abs/2612.07802'>Beyond Query Resampling: Reference-Pool Intervals for System Differences under LLM Relevance Judgments</a></td><td>19</td><td>0</td><td>NLP</td><td>LLM relevance judge를 reference pool에서 뽑아 query 재표집만 쓰는 구간보다 coverage를 0.84-0.89에서 0.98-0.99로 올린 평가 통계 방법임. 정보검색 평가 방법론이라 로봇과 무관하고 범위가 좁음</td></tr>
<tr><td>321</td><td><a href='https://arxiv.org/abs/2612.07278'>SwiftCrafter: Convergence-Aware Token Routing for Efficient LiDAR-Guided Driving Scene Reconstruction</a></td><td>18</td><td>3</td><td>3D Vision</td><td>주행 장면 재구성용 diffusion novel view 합성에서 이미 수렴한 token이 DiT 연산을 건너뛰게 하는 router와 LiDAR modal-decoupled attention을 제안한 SwiftCrafter임. 효율 개선 engineering이고 주행 데이터 한정임</td></tr>
<tr><td>322</td><td><a href='https://arxiv.org/abs/2612.07109'>A Solution to Room-by-Room Coverage for Autonomous Cleaning Robots</a></td><td>18</td><td>3</td><td>Mapping</td><td>occupancy grid를 watershed와 규칙으로 방과 복도로 나누는 청소로봇용 RoomsSeg 방법임. 고전 기법 조합이고 학습 요소와 정량 수치가 초록에 없음. novelty 낮음.</td></tr>
<tr><td>323</td><td><a href='https://arxiv.org/abs/2612.06681'>NeuronSpark-Vision: Parameter-Matched Spiking Visual Towers for Frozen Multimodal Models</a></td><td>18</td><td>2</td><td>LG</td><td>VLM의 dense visual tower를 spiking 순환 구조로 parameter 일치하게 교체해 원 인코더 품질의 95.7%를 유지함. FPGA 사례까지 있으나 neuromorphic 효율 연구이고 품질 손실이 있으며 로봇 정책과 거리가 멂</td></tr>
<tr><td>324</td><td><a href='https://arxiv.org/abs/2612.06672'>CT Reasoning with Fewer Visual Tokens through Adaptive 3D Inspection</a></td><td>18</td><td>1</td><td>Multimodal</td><td>CT를 먼저 거칠게 읽고 추론 중 필요한 부위만 세밀하게 다시 보는 ReViCT로 visual token을 1/4로 줄임. 결절 AUROC 0.949 대 0.808로 좋으나 의료 영상 도메인이고 로봇 관련성은 낮음. 필요한 곳만 다시 보는 adaptive inspection 발상은 active perception과 약하게 닿음</td></tr>
<tr><td>325</td><td><a href='https://arxiv.org/abs/2612.06766'>SAKI: Semantic-Aware Mask Distillation for Open-Vocabulary Dense Perception</a></td><td>18</td><td>1</td><td>CV</td><td>VFM이 만든 영역 mask로 CLIP 인코더를 intra-region 및 relational distillation하는 SAKI이며 open-vocabulary dense 인식 SOTA를 주장함. 벤치 개선형 증분 연구임</td></tr>
<tr><td>326</td><td><a href='https://arxiv.org/abs/2612.06956'>Criterion-guided Evidence Chain Composition and Symbolic Reasoning for Parent-Child Interaction Video Assessment</a></td><td>18</td><td>1</td><td>Video</td><td>부모-자녀 상호작용 영상 평가를 위해 criterion을 논리 프로그램으로 컴파일하고 3값 논리로 증거 충분성을 판정하는 EviChain임. 설계는 정교하나 임상 평가 도메인 특화 benchmark라 로봇 관련성 거의 없음</td></tr>
<tr><td>327</td><td><a href='https://arxiv.org/abs/2612.07132'>Unpaired Video-to-Point-Cloud Action Recognition via Topology-Guided Relational Alignment</a></td><td>18</td><td>1</td><td>CV</td><td>짝 없는 RGB 영상을 보조로 point cloud 행동 인식을 학습하기 위해 class 간 관계 topology를 정렬하는 Topo-RA임. 설정은 새로우나 action recognition benchmark 개선 수준이고 로봇 연결 약함</td></tr>
<tr><td>328</td><td><a href='https://arxiv.org/abs/2612.07147'>RIM-Hash: Retrievable Information Maximization Based Multiresolution Hash Encoding for Efficient Signal Fitting</a></td><td>18</td><td>1</td><td>3D Vision</td><td>multiresolution hash encoding 배치를 retrievable information maximization 문제로 재정의해 저정보 영역을 가벼운 fallback으로 보내는 RIM-Hash임. 파라미터 대비 충실도 개선은 분명하나 2D 이미지와 SDF fitting 범위이고 로봇 연결 약함</td></tr>
<tr><td>329</td><td><a href='https://arxiv.org/abs/2612.07329'>GaitDiffusion: Diffusion-based Gait Generation Conditioned on Parkinson&#x27;s Severity</a></td><td>18</td><td>1</td><td>CV</td><td>파킨슨 보행 생성 diffusion, 의료 응용 중심임</td></tr>
<tr><td>330</td><td><a href='https://arxiv.org/abs/2612.07194'>Extinguishing the Sparks of Weight-Space Programming: What Frontier LLMs Actually Do When They Read and Edit Neural Network Weights</a></td><td>18</td><td>1</td><td>LG</td><td>frontier LLM이 신경망 weight를 읽고 편집하는 능력을 통제 실험으로 평가해 weight 기반 행동 추론이 실패함을 보임. counterfactual control 주장은 흥미로우나 로봇과 거리 있음.</td></tr>
<tr><td>331</td><td><a href='https://arxiv.org/abs/2612.07486'>Rate, class, and the missing conserved quantity in language models</a></td><td>18</td><td>1</td><td>LG</td><td>LM 오류 누적을 rate와 growth class로 나누고 context에 한 commitment가 window 몇 번 뒤 chance로 떨어짐을 사전 등록 실험으로 보임. 장기 기억 한계 진단은 흥미로우나 가설 성격이 강하고 로봇과는 간접적임.</td></tr>
<tr><td>332</td><td><a href='https://arxiv.org/abs/2612.07180'>AgentEOS-Bench: Benchmarking LLM Agents for Multi-Satellite Earth Observation Scheduling</a></td><td>18</td><td>1</td><td>LG</td><td>다중 위성 관측 스케줄링에서 LLM agent가 solver를 처음부터 짜게 하는 AgentEOS-Bench임. 도메인이 위성 스케줄링이고 평가 틀 위주라 로봇 학습과 무관하고 novelty도 제한적임</td></tr>
<tr><td>333</td><td><a href='https://arxiv.org/abs/2612.06481'>TimelyAD: Audio Description Generation with Spoken-Time Awareness</a></td><td>18</td><td>0</td><td>Video</td><td>대사 타이밍을 고려해 영화 audio description을 한 번에 생성하는 TimelyAD이며 time budget token이 특징임. 시각장애인 접근성용 캡셔닝이라 로봇과 무관해 낮게 봄</td></tr>
<tr><td>334</td><td><a href='https://arxiv.org/abs/2612.07383'>CycleDrift: One-Step Unpaired Image Translation with Drifting Models</a></td><td>18</td><td>0</td><td>Generative</td><td>unpaired 이미지 변환에 drifting model 적용, 로봇 관련 약함</td></tr>
<tr><td>335</td><td><a href='https://arxiv.org/abs/2612.07756'>Crossover Diagnostics for Frozen and Fine-Tuned Transfer Recognition</a></td><td>18</td><td>0</td><td>LG</td><td>frozen 대 fine-tuned 전이 비교 진단, 이론 분석 위주임</td></tr>
<tr><td>336</td><td><a href='https://arxiv.org/abs/2612.07869'>PathoVERA: Learning and Using Visual Evidence for Generalizable Pathology Reasoning</a></td><td>18</td><td>0</td><td>Multimodal</td><td>병리 VLM 근거 학습임</td></tr>
<tr><td>337</td><td><a href='https://arxiv.org/abs/2612.06607'>Laal: An Architecture for Causally-Grounded Generative Agent Simulation</a></td><td>18</td><td>0</td><td>AI</td><td>LLM과 system dynamics 결합 agent 시뮬레이션임</td></tr>
<tr><td>338</td><td><a href='https://arxiv.org/abs/2612.06649'>High-Probability Generalization Analysis of LoRA Training by SGD</a></td><td>18</td><td>0</td><td>LG</td><td>LoRA 일반화 이론임</td></tr>
<tr><td>339</td><td><a href='https://arxiv.org/abs/2612.06928'>Fast and Slow Thinking in AI</a></td><td>18</td><td>0</td><td>NLP</td><td>adaptive-compute MoE 비교임</td></tr>
<tr><td>340</td><td><a href='https://arxiv.org/abs/2612.06563'>Same Diagnosis, Different Evidence Maps: A &quot;Rashomon Effect&quot; in Clinical Evidence Appraisal</a></td><td>18</td><td>0</td><td>NLP</td><td>정답이 같은 LLM들이 임상 근거 지도를 다르게 만든다는 Rashomon 효과를 의학 QA에서 보임. 분석 연구이고 로봇과 무관함.</td></tr>
<tr><td>341</td><td><a href='https://arxiv.org/abs/2612.07240'>GraphGram: Compressing LLM Input Embeddings with Shared Spelling Graphs</a></td><td>18</td><td>0</td><td>NLP</td><td>토큰 철자 그래프로 입력 embedding을 압축하는 GraphGram임. 35.5배 저장 감소에 perplexity 7.0% 상승이고 로봇과 무관함.</td></tr>
<tr><td>342</td><td><a href='https://arxiv.org/abs/2612.06844'>Predictive SaTE: Predicting Link Survival for Traffic Engineering in Dynamic LEO Satellite Networks</a></td><td>18</td><td>0</td><td>LG</td><td>LEO 위성망에서 다음 snapshot의 inter-satellite link 생존을 예측해 낮은 health edge를 걸러내는 Predictive SaTE임. solver를 고정해 예측 효과를 분리한 설계는 깔끔하나 통신망 응용이고 로봇과 무관함.</td></tr>
<tr><td>343</td><td><a href='https://arxiv.org/abs/2612.06918'>FrontierDrugBench: Benchmarking Intrinsic LLM Capabilities Across Drug Discovery and Development</a></td><td>18</td><td>0</td><td>AI</td><td>질병 생물학부터 임상까지 5개 영역 1,154개 과제로 frontier LLM 12종의 신약 개발 능력을 재는 benchmark임. 전문가 설계는 장점이나 도메인 평가 자원이라 방법 novelty와 로봇 관련성이 낮음.</td></tr>
<tr><td>344</td><td><a href='https://arxiv.org/abs/2612.07138'>SHARP: A Self-Improving Hyperspectral Agent for Restoration and Planning</a></td><td>17</td><td>1</td><td>CV</td><td>hyperspectral 복원 도구의 부족한 부분을 coding agent가 채워 가는 self-improving 복원 agent SHARP임. agent 구성은 흥미로우나 hyperspectral 복원 도메인 한정이라 로봇과 무관함</td></tr>
<tr><td>345</td><td><a href='https://arxiv.org/abs/2612.06914'>Frugal-GS: Democratizing Large-Scale 3DGS Training via Locality-Diversity Aware Image Reordering and Attribute-wise Sparse Adam</a></td><td>16</td><td>2</td><td>3D Vision</td><td>이미지 재정렬과 attribute별 sparse Adam으로 CPU offloading 3DGS 학습을 1.26-1.57배 빠르게 함. 시스템 최적화 성격이고 새 표현이나 원리는 아님</td></tr>
<tr><td>346</td><td><a href='https://arxiv.org/abs/2612.06853'>ReGMI: Refreshable Gradient-Matched Distilled Images for Class-Incremental Learning</a></td><td>16</td><td>1</td><td>CV</td><td>class당 합성 이미지 1장을 유지하며 gradient 조정으로 class-incremental learning을 하는 ReGMI임. 이미지 분류 CIL 벤치의 증분 개선임</td></tr>
<tr><td>347</td><td><a href='https://arxiv.org/abs/2612.07131'>Multimodal Temporal Alignment for Video In-Context Learning</a></td><td>16</td><td>1</td><td>Video</td><td>video in-context learning의 demonstration 선택을 text 유사도 엔트로피와 segment 수준 temporal alignment로 하는 MTA임. 선택 heuristic 개선이고 로봇 관련성 낮음</td></tr>
<tr><td>348</td><td><a href='https://arxiv.org/abs/2612.07245'>Chebyshev Differential Flows for Shape Matching and Interpolation with Endpoint Guidance</a></td><td>16</td><td>1</td><td>Graphics</td><td>끝점만 아는 shape matching과 보간을 Chebyshev 다항식 Jacobian 궤적으로 푸는 CheF임. 수학적으로 정교하나 mesh 보간 문제라 로봇과 무관함</td></tr>
<tr><td>349</td><td><a href='https://arxiv.org/abs/2612.07676'>Minimalist Recursive Self-Improvement: Autonomous Strategy Evolution and Its Stability Limits</a></td><td>16</td><td>1</td><td>NLP</td><td>외부 scaffold 없이 이진 정답 검증과 Dr. GRPO만으로 Qwen2.5-Math-1.5B를 재귀 자기개선하고 안정성 한계를 분석함. 수학 추론 LLM 설정이고 로봇과 거리 있음.</td></tr>
<tr><td>350</td><td><a href='https://arxiv.org/abs/2612.07792'>HaarSAE: A Concept Is a Neighbourhood, Not an Atom</a></td><td>16</td><td>1</td><td>CV</td><td>SAE 사전을 Haar wavelet 근접 손실로 이진 트리 구조로 조직해 개념을 이웃 단위로 해석하게 함. 해석 도구로 참신하나 ImageNet ViT 분류 범위에 그침.</td></tr>
<tr><td>351</td><td><a href='https://arxiv.org/abs/2612.06874'>RednoteMT:Technical Report</a></td><td>16</td><td>0</td><td>NLP</td><td>소셜 미디어 번역 모델 RednoteMT의 기술 보고서임. 문화적 비효과 번역률 4.49% 보고하나 특정 도메인 모델 개발이고 로봇과 무관함.</td></tr>
<tr><td>352</td><td><a href='https://arxiv.org/abs/2612.07320'>Information Principle Guided Structure Refinement for Robust Signed Graph Learning</a></td><td>16</td><td>0</td><td>LG</td><td>RobSign은 structural entropy 최소화로 signed graph의 noisy link를 정제함. AAAI 채택이나 graph 노이즈 강건성 기법의 점진적 개선이고 로봇과 무관함</td></tr>
<tr><td>353</td><td><a href='https://arxiv.org/abs/2612.07308'>Lethe: A Physics-Initialized State-Space Policy for Closed-Loop Propofol Anesthesia</a></td><td>15</td><td>2</td><td>RL</td><td>미분 가능 시뮬레이션으로 학습한 recurrent policy를 모델 기반 제어기 사다리와 비교해 propofol 마취 제어에서 학습의 이득을 분해함. 제어 비교 분석은 깔끔하나 시뮬레이션 의료 응용임.</td></tr>
<tr><td>354</td><td><a href='https://arxiv.org/abs/2612.07512'>Vision2Radio: Generalizable Radio Propagation Prediction from Multi-View Images</a></td><td>15</td><td>1</td><td>3D Vision</td><td>이미지에서 radio propagation 예측, 로봇 관련 약함</td></tr>
<tr><td>355</td><td><a href='https://arxiv.org/abs/2612.07843'>GeoStitch: One Geometry to Stitch Them All</a></td><td>15</td><td>1</td><td>3D Vision</td><td>3D 기하 기반 이미지 stitching임</td></tr>
<tr><td>356</td><td><a href='https://arxiv.org/abs/2612.07385'>Scaling Enables Generalist Brain MRI Foundation Models</a></td><td>15</td><td>0</td><td>CV</td><td>brain MRI 대규모 foundation model, 도메인 특화 scale-up임</td></tr>
<tr><td>357</td><td><a href='https://arxiv.org/abs/2612.07446'>Spatially Adaptive Convolutions via Attention-Routed Expert Mixtures</a></td><td>15</td><td>0</td><td>CV</td><td>conv autoencoder의 spatial adaptive expert 구조, 소규모 module 수준임</td></tr>
<tr><td>358</td><td><a href='https://arxiv.org/abs/2612.06333'>Adversarial stability of null-space and residual networks</a></td><td>15</td><td>0</td><td>LG</td><td>null-space 네트워크 적대적 안정성 이론임</td></tr>
<tr><td>359</td><td><a href='https://arxiv.org/abs/2612.06446'>Scaling Parallel Spiking Language Models on WikiText-2: Benchmarking StateLeaky and Two Higher-Order Extensions</a></td><td>15</td><td>0</td><td>LG</td><td>spiking 언어 모델 벤치마크임</td></tr>
<tr><td>360</td><td><a href='https://arxiv.org/abs/2612.06495'>Revisiting Doob&#x27;s Lagrangian for Underdamped Langevin Dynamics</a></td><td>15</td><td>0</td><td>LG</td><td>분자 경로 샘플링 이론임</td></tr>
<tr><td>361</td><td><a href='https://arxiv.org/abs/2612.06527'>Hybrid ACNs: Unifying Auto-Compressing and Residual Architectures</a></td><td>15</td><td>0</td><td>LG</td><td>ResNet과 ACN 통합 아키텍처임</td></tr>
<tr><td>362</td><td><a href='https://arxiv.org/abs/2612.06719'>KANRoute: Learned Adaptive Expert Routing for Energy-Efficient Mixture-of-Experts Language Models</a></td><td>15</td><td>0</td><td>NLP</td><td>MoE 라우팅 에너지 효율 retrofit임</td></tr>
<tr><td>363</td><td><a href='https://arxiv.org/abs/2612.07026'>Learning Token-Population Geometry for Sparse Mixture-of-Experts</a></td><td>15</td><td>0</td><td>NLP</td><td>sparse MoE 라우팅 기하임</td></tr>
<tr><td>364</td><td><a href='https://arxiv.org/abs/2612.07623'>SPEAR: Span-focused and Persona-Enhanced AI Text Detection</a></td><td>15</td><td>0</td><td>NLP</td><td>persona와 span 단위 AI paraphrase를 포함한 AI 생성 텍스트 탐지 dataset SPEAR를 공개함. 데이터셋 기여가 중심이고 로봇과 무관함.</td></tr>
<tr><td>365</td><td><a href='https://arxiv.org/abs/2612.06555'>Foundation Modeling for Payment Intelligence</a></td><td>15</td><td>0</td><td>AI</td><td>결제 거래 데이터 위의 foundation model들을 정리한 분야 서베이임. 새 방법이 없고 결제 도메인이라 로봇과 무관함.</td></tr>
<tr><td>366</td><td><a href='https://arxiv.org/abs/2612.06692'>From Dynamic Gating to Static Masks: Learned Channel Pruning for YOLO, Measured from Consumer GPUs to the Edge</a></td><td>14</td><td>2</td><td>CV</td><td>YOLO의 학습된 static channel mask pruning을 소비자 GPU부터 Jetson까지 측정함. 지연 이득이 기기별로 작거나 없다는 정직한 보고이나 점증적 엔지니어링이고 새로운 원리는 없음</td></tr>
<tr><td>367</td><td><a href='https://arxiv.org/abs/2612.06771'>EVHW: An RGB-Event Dataset and Benchmark for Roadside Highway Perception Across Lighting Conditions</a></td><td>14</td><td>2</td><td>CV</td><td>고속도로 노변의 RGB-Event 쌍 데이터셋 EVHW로 조명 조건별 차량 검출을 평가함. 무조명 야간에서 event 모델이 우세하다는 관찰은 있으나 데이터셋 기여이고 로봇과 거리가 있음</td></tr>
<tr><td>368</td><td><a href='https://arxiv.org/abs/2612.07281'>Rethinking Drone-View Geo-Localization under Long-Term Temporal Drift</a></td><td>14</td><td>2</td><td>CV</td><td>위성 영상이 1995~2025년에 걸쳐 변하는 상황의 드론 시점 geo-localization을 위해 University-1652 확장 benchmark와 geometric distillation AGKD를 제안함. 새 benchmark 설정은 유용하나 retrieval 개선 중심이고 로봇 연결 약함</td></tr>
<tr><td>369</td><td><a href='https://arxiv.org/abs/2612.07176'>Real-time estimation of vertical ground reaction force from a 3D-printed piezoelectret insole using causal nonlinear regression</a></td><td>14</td><td>2</td><td>Signal</td><td>압전 insole에서 수직 지면반력을 인과적 회귀로 추정함. 참가자 1명 트레드밀 데이터이고 로봇 학습과 거리가 멂. 기여가 센서 신호처리 수준임.</td></tr>
<tr><td>370</td><td><a href='https://arxiv.org/abs/2612.06996'>PreFeR: Preservation-aware Feature Refinement for Partially Relevant Video Retrieval</a></td><td>14</td><td>1</td><td>Video</td><td>partially relevant video retrieval에서 CLIP 프레임 feature를 보존하며 temporal residual을 주입하는 PreFeR임. retrieval benchmark 개선형 module 추가라 incremental하고 로봇 연결 없음</td></tr>
<tr><td>371</td><td><a href='https://arxiv.org/abs/2612.07246'>PLID: Pixel-Latent Integration for High-Fidelity Image Motion Deblurring with One-Step Diffusion</a></td><td>14</td><td>1</td><td>Generative</td><td>모션 블러 제거를 pretrained diffusion transformer의 DINO 구조 guidance와 patch-to-pixel 잔차 보정으로 one-step 처리하는 PLID임. 복원 지표 개선형 module 조합이라 incremental함</td></tr>
<tr><td>372</td><td><a href='https://arxiv.org/abs/2612.07425'>Does a Learned Divider Pay? An Audit of Neural Divide-and-Conquer for Large-Scale Combinatorial Optimisation</a></td><td>14</td><td>1</td><td>LG</td><td>neural divide-and-conquer 조합최적화에서 단순 휴리스틱 divider가 학습 divider와 같거나 낫다는 audit 분석임. 부정적 결과로 유용하나 범위 좁고 로봇 무관.</td></tr>
<tr><td>373</td><td><a href='https://arxiv.org/abs/2612.07596'>MOST: Model Merging via Orthogonal Space Transformation</a></td><td>14</td><td>1</td><td>LG</td><td>직교 변환으로 merging 공간을 최적화해 PEFT adapter 간 간섭을 줄이는 model merging임. 기존 방법 대비 벤치마크 개선 수준이라 incremental임.</td></tr>
<tr><td>374</td><td><a href='https://arxiv.org/abs/2612.07603'>Run Exact, Rest Compressed: Slot-Efficient Recurrent State Caching for Hybrid LLM Serving</a></td><td>14</td><td>1</td><td>LG</td><td>하이브리드 LLM 서빙에서 running state는 fp32, resting state는 int8로 두는 StateTier로 처리량 최대 2.2배를 얻음. 서빙 시스템 최적화이고 로봇 무관.</td></tr>
<tr><td>375</td><td><a href='https://arxiv.org/abs/2612.07667'>Chromatic Gibbs Sampling for Long-Range Data Assimilation</a></td><td>14</td><td>1</td><td>LG</td><td>Markov-local 생성모델을 Gibbs sampling으로 합성해 장거리 data assimilation의 목표 분포로 수렴시킴. 기상·난류 응용이고 로봇 직접 연결 약함.</td></tr>
<tr><td>376</td><td><a href='https://arxiv.org/abs/2612.07719'>Sensing Downstream Uncertainty via Spectral-Adaptive Conformal Prediction</a></td><td>14</td><td>1</td><td>CV</td><td>autoencoder 복원 오차와 모델 Jacobian 곱으로 입력을 나눠 보정하는 label-free conformal prediction으로 원격탐사 covariate shift를 다룸. 위성 영상 한정이고 로봇 무관.</td></tr>
<tr><td>377</td><td><a href='https://arxiv.org/abs/2612.07814'>Feynman-0 Flash: First Steps Toward Scalable RL on Science Tasks</a></td><td>14</td><td>1</td><td>NLP</td><td>물리 연구 과제로 agentic RL을 해 다른 과학과 코딩 벤치마크로 이전됨을 보인 LLM 에이전트임. 로봇과 무관하고 벤치마크 수치 중심.</td></tr>
<tr><td>378</td><td><a href='https://arxiv.org/abs/2612.07771'>Agent One Technical Report</a></td><td>14</td><td>1</td><td>CV</td><td>유방촬영, 흉부 X-ray, 뇌 MRI용 AI 모듈을 PACS에 통합한 Agent One 기술 보고서임. 임상 평가는 폭넓으나 제품 기술 문서이고 새 방법이 없으며 로봇과 무관함</td></tr>
<tr><td>379</td><td><a href='https://arxiv.org/abs/2612.06662'>COIN: Training-Free Remote-Sensing Mapping From a Few Labeled Regions via TabPFN In-Context Learning</a></td><td>14</td><td>0</td><td>CV</td><td>TabPFN in-context 예측으로 소수 라벨 영역에서 원격탐사 지도를 학습 없이 만드는 COIN임. 연기 F1 0.71로 tree 기반 대비 앞서지만 로봇과 무관한 응용 사례임</td></tr>
<tr><td>380</td><td><a href='https://arxiv.org/abs/2612.07192'>Zero-Shot Brain-to-Image Retrieval</a></td><td>14</td><td>0</td><td>Multimodal</td><td>fMRI에서 이미지를 zero-shot으로 검색하기 위해 fLoc 지도를 학습 시에만 쓰는 privileged distillation BIRD임. 뇌 디코딩 분야에서는 설정이 참신하나 로봇과 무관함</td></tr>
<tr><td>381</td><td><a href='https://arxiv.org/abs/2612.07274'>Compatible Constraint Pools Direct Unseen Capability Formation</a></td><td>14</td><td>0</td><td>LG</td><td>modular multiplication 등 장난감 설정에서 제약 pool이 호환될 때 unseen capability가 생김을 보임. 이론 주장이 크고 실험이 작은 합성 과제에 한정됨.</td></tr>
<tr><td>382</td><td><a href='https://arxiv.org/abs/2612.07534'>VISTA: Efficient Multi-Teacher On-Policy Distillation for Large Language Models via Routing-Preserving Importance Sampling</a></td><td>14</td><td>0</td><td>NLP</td><td>routed teacher를 control variate로 써서 multi-teacher on-policy distillation 비용을 teacher 수와 무관하게 만든 LLM distillation임. 효율 개선 수준이고 로봇 무관.</td></tr>
<tr><td>383</td><td><a href='https://arxiv.org/abs/2612.07748'>Distillation Without Completion: Decoupling On-Policy Distillation from Full Vocabularies and Full Rollouts</a></td><td>14</td><td>0</td><td>NLP</td><td>후보 어휘 부분집합 KL과 미완료 rollout 조기 갱신으로 on-policy distillation 처리량을 29.1% 올림. LLM 학습 효율 공학이고 로봇 무관.</td></tr>
<tr><td>384</td><td><a href='https://arxiv.org/abs/2612.06691'>The Selection Rule Can Reverse LLM Abliteration Tool Comparisons: A Case Study of Heretic 1.x and 2.0 on Qwen2.5</a></td><td>14</td><td>0</td><td>NLP</td><td>abliteration 도구 비교에서 selection rule이 결론을 뒤집을 수 있음을 Qwen2.5로 보임. 보안 평가 방법론 주의이고 한 모델 단일 search라 일반성 약함. 로봇과 무관함.</td></tr>
<tr><td>385</td><td><a href='https://arxiv.org/abs/2612.07863'>LLMs for Reliable and Robust Emotion Annotations in Financial Corpora</a></td><td>14</td><td>0</td><td>NLP</td><td>GPT-4o로 실적발표 콜의 발화에 감정 라벨과 설명을 달게 하는 2단계 prompt 틀을 평가함. 금융 도메인 annotation 신뢰도 연구로 로봇과 무관하고 기법도 prompt 설계 수준임.</td></tr>
<tr><td>386</td><td><a href='https://arxiv.org/abs/2612.07926'>UnderPar: A Budget-Capped LLM Agent Harness for Lean Proof Optimization</a></td><td>13</td><td>0</td><td>LG</td><td>Lean Refactor Arena용 UnderPar는 delta conversation 캐싱과 규칙 기반 편집으로 Lean 증명을 줄여 리더보드 84.71%를 얻음. 대회 제출용 harness 엔지니어링이고 로봇과 무관하며 일반화 가능한 기여가 작음</td></tr>
<tr><td>387</td><td><a href='https://arxiv.org/abs/2612.07212'>IRMA: Irregular Multivariate Time Series Forecasting and Classification with Transformers</a></td><td>12</td><td>1</td><td>LG</td><td>관측 token에 시간·값·채널을 넣어 decoder-only Transformer로 불규칙 다변량 시계열을 예측함. MSE 0.9% 개선 수준이라 incremental임.</td></tr>
<tr><td>388</td><td><a href='https://arxiv.org/abs/2612.07598'>Out of Book: Predicting Human Chess Moves When Opening Theory Disappears</a></td><td>12</td><td>1</td><td>LG</td><td>Chess960에서 Maia-3 인간 수 예측이 크게 나빠지나 큰 모델이 적은 데이터로 더 잘 적응함을 보임. 분포 밖 일반화 관찰이나 체스 한정이고 로봇 무관.</td></tr>
<tr><td>389</td><td><a href='https://arxiv.org/abs/2612.07610'>Reservoir Computing Architectures with Rational Readouts: Enhanced Expressivity at Linear-Regression Cost</a></td><td>12</td><td>1</td><td>LG</td><td>reservoir computing에 Padé식 rational readout을 넣고도 선형 회귀로 학습해 혼돈계 예측을 안정화함. 작은 확장이고 로봇 직접 연결 약함.</td></tr>
<tr><td>390</td><td><a href='https://arxiv.org/abs/2612.06717'>RealCASSI: Bridging the Simulation-to-Real Gap in Spectral Snapshot Compressive Imaging with Physics-Guided One-Step Diffusion</a></td><td>12</td><td>0</td><td>CV</td><td>실제 CASSI 열화를 모사한 파이프라인과 one-step diffusion prior로 분광 스냅샷 영상 복원 격차를 줄이는 RealCASSI임. 계산 영상 분야 전문 주제로 로봇과 무관함</td></tr>
<tr><td>391</td><td><a href='https://arxiv.org/abs/2612.06744'>Group-regularized Adaptive Structured Pruning</a></td><td>12</td><td>0</td><td>LG</td><td>그룹 희소 정규화 세기를 group norm에 맞춰 적응시키는 structured pruning GASP임. 언어와 비전 여러 모델에서 휴리스틱과 비슷한 성능을 내는 일반 압축 연구이고 로봇과 무관함</td></tr>
<tr><td>392</td><td><a href='https://arxiv.org/abs/2612.07069'>MINT: Modality-Interaction Transition Matching for Multimodal Dataset Distillation</a></td><td>12</td><td>0</td><td>Multimodal</td><td>image-text dataset distillation에서 두 projector의 parameter 거리 대신 cross-modal 상호작용 방향을 맞추는 MINT임. Flickr30K, MS-COCO retrieval 지표 개선이 기여이고 incremental하며 로봇 무관임</td></tr>
<tr><td>393</td><td><a href='https://arxiv.org/abs/2612.07145'>MedKAD: Knowledge-Aligned On-Policy Distillation for Medical Visual Question Answering</a></td><td>12</td><td>0</td><td>Multimodal</td><td>의료 VQA의 on-policy distillation에서 의학 지식과 학생 학습 방향이 맞는 위치에 가중치를 더 주는 MedKAD임. OmniMedVQA 평균 10퍼센트포인트 이상 오르나 의료 도메인 fine-tuning 성격이고 로봇 무관임</td></tr>
<tr><td>394</td><td><a href='https://arxiv.org/abs/2612.07234'>SCI: Style Confounder Intervention for Cross-Domain Few-Shot Medical Image Segmentation</a></td><td>12</td><td>0</td><td>CV</td><td>cross-domain few-shot 의료 분할에서 스타일을 confounder로 보고 backdoor adjustment를 근사하는 SCI임. causal 틀은 맞으나 의료 분할 benchmark 개선 수준임</td></tr>
<tr><td>395</td><td><a href='https://arxiv.org/abs/2612.07432'>ECSD: Edge-Constrained Shape Diffusion for Cross-Domain Plant Disease Diagnosis</a></td><td>12</td><td>0</td><td>CV</td><td>식물 병해 진단 데이터 증강임</td></tr>
<tr><td>396</td><td><a href='https://arxiv.org/abs/2612.07483'>GroundTeX: From Tagged PDF Compilation to Faithful Training Data for Document Parsing</a></td><td>12</td><td>0</td><td>CV</td><td>문서 파싱 학습 데이터 생성 파이프라인임</td></tr>
<tr><td>397</td><td><a href='https://arxiv.org/abs/2612.07484'>Crossover Sketching: Creating Child Sketches from the Strokes of Their Parents</a></td><td>12</td><td>0</td><td>CV</td><td>스케치 stroke 재조합 생성, 로봇과 무관함</td></tr>
<tr><td>398</td><td><a href='https://arxiv.org/abs/2612.07564'>Dual Encoder Vision Language Model for Transductive Zero-shot Land Usage Classification</a></td><td>12</td><td>0</td><td>CV</td><td>토지 이용 zero-shot 분류, 무관함</td></tr>
<tr><td>399</td><td><a href='https://arxiv.org/abs/2612.07762'>Vision-Language Identity Reranking for Text-to-Image Person Retrieval</a></td><td>12</td><td>0</td><td>CV</td><td>person retrieval reranking임</td></tr>
<tr><td>400</td><td><a href='https://arxiv.org/abs/2612.07929'>BioGait: Biomechanically Informed Spatiotemporal Representation for Parkinsonian Gait Assessment</a></td><td>12</td><td>0</td><td>CV</td><td>파킨슨 보행 평가임</td></tr>
<tr><td>401</td><td><a href='https://arxiv.org/abs/2612.07945'>CutTex: Sharp Heat Kernel Textures via Learnable Cuts and Heights</a></td><td>12</td><td>0</td><td>3D Vision</td><td>mesh heat kernel texture 개선임</td></tr>
<tr><td>402</td><td><a href='https://arxiv.org/abs/2612.07143'>GaNsZO: Gauss-Newton Step-sized Zeroth-Order Optimization for Memory-Efficient LLM Fine-Tuning</a></td><td>12</td><td>0</td><td>LG</td><td>Gauss-Newton 방향 2차 미분으로 step size를 정하는 zeroth-order LLM fine-tuning 옵티마이저임. HiZOO 대비 메모리 43% 절감이나 효율 개선 수준이고 로봇 무관.</td></tr>
<tr><td>403</td><td><a href='https://arxiv.org/abs/2612.07744'>Steering Flexible-Size Molecular Generation via RL on Trans-Dimensional Flows</a></td><td>12</td><td>0</td><td>RL</td><td>원자 삽입·삭제로 차원이 바뀌는 분자 생성 흐름을 parameterized-action MDP로 RL fine-tuning함. 분자 설계 응용이고 로봇 무관.</td></tr>
<tr><td>404</td><td><a href='https://arxiv.org/abs/2612.06575'>Evaluating the Efficacy of Emotion Steering in Large Language Model-Based Virtual Patients</a></td><td>12</td><td>0</td><td>NLP</td><td>가상 환자 LLM의 감정 steering을 prompt와 vector injection으로 비교함. 응용 평가이고 벡터 주입이 정렬은 높으나 임상 충실도는 낮음. 로봇과 무관함.</td></tr>
<tr><td>405</td><td><a href='https://arxiv.org/abs/2612.07244'>AraCuisine: Culturally Grounded Instruction-Tuning and Benchmarking for Arabic Culinary Reasoning</a></td><td>12</td><td>0</td><td>NLP</td><td>아랍 요리 레시피 6.5만 건으로 instruction 데이터와 benchmark를 만든 문화 특화 자원 논문임. 로봇과 무관하고 방법 novelty가 데이터 구축 수준이라 낮게 봄.</td></tr>
<tr><td>406</td><td><a href='https://arxiv.org/abs/2612.07056'>O-JARA: O-RAN-centric Joint Admission Control and Resource Allocation for Service-level Guarantee</a></td><td>12</td><td>0</td><td>LG</td><td>6G O-RAN에서 UE별 SLA를 지키도록 접속 제어와 자원 할당을 함께 푸는 O-JARA임. 통신망 최적화 응용이고 로봇과 무관하며 방법도 도메인 특화임.</td></tr>
<tr><td>407</td><td><a href='https://arxiv.org/abs/2612.07408'>Evaluating Jev for LLM Moderation and Cascaded Guardrails</a></td><td>12</td><td>0</td><td>NLP</td><td>상용 moderation 모델 Jev를 Llama Guard 4, Qwen3Guard와 비교 평가함. F1 약 9점 우위 등 수치는 있으나 상용 제품 평가이고 새로운 아이디어가 없으며 로봇과 무관함</td></tr>
<tr><td>408</td><td><a href='https://arxiv.org/abs/2612.07501'>VarValve: An Adjustable Membrane Valve for Fluidic Control in Soft Robots</a></td><td>10</td><td>2</td><td>Soft Robotics</td><td>높이 조절형 막 밸브 VarValve의 유량 특성 측정임. 하드웨어 특성화이고 학습이나 제어 기여 없으며 동적 거동은 미검증임.</td></tr>
<tr><td>409</td><td><a href='https://arxiv.org/abs/2612.06871'>LoCoFlow: Global Context-Guided Generative Flow Model for High-Resolution Local Motion Deblurring</a></td><td>10</td><td>1</td><td>CV</td><td>사전학습 flow 모델로 국소 모션 블러를 one-step으로 복원하는 LoCoFlow와 DEPD 지표임. 영상 복원 응용이고 로봇 연결이 없음</td></tr>
<tr><td>410</td><td><a href='https://arxiv.org/abs/2612.06878'>Learning Subject-Specific Adaptation for Emotion Understanding</a></td><td>10</td><td>1</td><td>CV</td><td>hypernetwork가 만든 low-rank 파라미터로 감정 인식을 개인별로 보정하는 프레임워크임. 감정 인식 개인화이고 로봇과 무관한 증분 연구임</td></tr>
<tr><td>411</td><td><a href='https://arxiv.org/abs/2612.07687'>Representing Uncertainty in Stochastic Programming Using SPNs</a></td><td>10</td><td>1</td><td>LG</td><td>sum-product network로 불확실성을 표현해 chance constraint를 최적화 문제에 직접 넣음. newsvendor에서 이득이 있으나 OR 응용이고 knapsack에서는 단순 baseline과 비슷함.</td></tr>
<tr><td>412</td><td><a href='https://arxiv.org/abs/2612.07730'>Beyond Synthetic Priors: Context-Aware Learning Curve Extrapolation for Data Collection</a></td><td>10</td><td>1</td><td>LG</td><td>실제 learning curve 데이터로 학습한 transformer(PFN)로 데이터 수집량을 예측함. 표 형식 분류 벤치마크 개선 수준이고 로봇 무관.</td></tr>
<tr><td>413</td><td><a href='https://arxiv.org/abs/2612.07894'>Context-Aware Generative Imputation for Robust Multimodal Learning in Missing Modality Scenarios</a></td><td>10</td><td>1</td><td>Multimodal</td><td>latent 표현 imputation으로 missing modality를 다루는 CEPA를 MIMIC와 MOSEI에서 평가함. 비슷하거나 약간 나은 수준이라 incremental임.</td></tr>
<tr><td>414</td><td><a href='https://arxiv.org/abs/2612.06730'>DUAL-Med: Dynamic Unified Aggregation of Layerwise Representations for Global-Local Medical Vision-Language Pre-training</a></td><td>10</td><td>0</td><td>CV</td><td>3D CT 의료 VLP에 dynamic layer fusion과 hierarchical masked modeling을 더한 DUAL-Med임. 의료 영상 내 벤치 개선 수준이라 로봇과 무관함</td></tr>
<tr><td>415</td><td><a href='https://arxiv.org/abs/2612.06841'>CARPO: Calibrated Affective Reasoning Policy Optimization for Multimodal Emotion Recognition</a></td><td>10</td><td>0</td><td>Multimodal</td><td>GRPO에 correctness 게이트 보상을 달아 멀티모달 감정 인식 추론을 개선하는 CARPO임. 감정 인식 벤치 개선이고 로봇과 무관함</td></tr>
<tr><td>416</td><td><a href='https://arxiv.org/abs/2612.07018'>Advancing Multimodal Large Language Models for Oracle Bone Inscription Interpretation via Grounded Chain-of-Thought</a></td><td>10</td><td>0</td><td>Multimodal</td><td>갑골문 해석을 위한 grounded CoT dataset OBI-GCoT와 다단계 학습 OBIVR을 제안함. 도메인 특화 dataset fine-tuning 중심이고 로봇과 무관해 낮은 점수임</td></tr>
<tr><td>417</td><td><a href='https://arxiv.org/abs/2612.07183'>VLPolypSeg: Video-Level Weakly Supervised Polyp Segmentation in Colonoscopy Videos</a></td><td>10</td><td>0</td><td>CV</td><td>대장 내시경 영상 polyp 분할을 recording 수준 label로 MedSAM2 feature에서 top-k MIL로 학습하는 VLPolypSeg임. 의료 분할 benchmark 개선이고 평가 결과로 일부 설계를 정했다고 스스로 밝힘</td></tr>
<tr><td>418</td><td><a href='https://arxiv.org/abs/2612.07396'>Gaining Trust in Automatic Face Recognition through Visualization</a></td><td>10</td><td>0</td><td>CV</td><td>얼굴 인식 설명 시각화, 관련성 낮음</td></tr>
<tr><td>419</td><td><a href='https://arxiv.org/abs/2612.07516'>DYNAMITE: An Audio-Driven Talking Head Dataset with Natural Head Pose and Gaze</a></td><td>10</td><td>0</td><td>Video</td><td>talking head 데이터셋임</td></tr>
<tr><td>420</td><td><a href='https://arxiv.org/abs/2612.07707'>BioCL-MP: Biological Correspondence Learning for Missing-Modality Prediction in Wild Ginseng Assessment</a></td><td>10</td><td>0</td><td>CV</td><td>산삼 평가 missing modality 응용임</td></tr>
<tr><td>421</td><td><a href='https://arxiv.org/abs/2612.07933'>An Ontology-Guided Chest CT Foundation Model with Large-Scale Radiology Report Supervision</a></td><td>10</td><td>0</td><td>CV</td><td>흉부 CT foundation model임</td></tr>
<tr><td>422</td><td><a href='https://arxiv.org/abs/2612.06337'>BitECG: Ultra-Compact 1.58-bit Ternary Neural Networks for Real-Time Edge ECG Biometrics</a></td><td>10</td><td>0</td><td>LG</td><td>ECG 생체인식 ternary 네트워크임</td></tr>
<tr><td>423</td><td><a href='https://arxiv.org/abs/2612.06338'>Improving and Learning to Guide Heuristics for 2-Edge-Connectivity Augmentation: Efficient, Lightweight, and Generalizable</a></td><td>10</td><td>0</td><td>LG</td><td>그래프 조합 최적화 휴리스틱임</td></tr>
<tr><td>424</td><td><a href='https://arxiv.org/abs/2612.06593'>CRPS-Var: Variational data assimilation of noisy and extremely sparse observations</a></td><td>10</td><td>0</td><td>LG</td><td>data assimilation 기법임</td></tr>
<tr><td>425</td><td><a href='https://arxiv.org/abs/2612.06640'>Differentiation-Fourier Duality:Frequency-Resident Training for Fourier Neural Operators</a></td><td>10</td><td>0</td><td>LG</td><td>FNO 학습 메모리 효율임</td></tr>
<tr><td>426</td><td><a href='https://arxiv.org/abs/2612.06661'>Literature-Grounded Bayesian Optimization for Sample-Efficient Molecular and Materials Discovery</a></td><td>10</td><td>0</td><td>LG</td><td>문헌 기반 Bayesian optimization임</td></tr>
<tr><td>427</td><td><a href='https://arxiv.org/abs/2612.06701'>When Does Model Space Strip Nuisance Information? A Feasibility Theory and Closed-Form Mechanisms for Fault Diagnosis</a></td><td>10</td><td>0</td><td>LG</td><td>고장 진단 모델 공간 이론임</td></tr>
<tr><td>428</td><td><a href='https://arxiv.org/abs/2612.06880'>LIMBO: LLM-Guided Interpretable Mechanism-Calibrated Bayesian Optimization</a></td><td>10</td><td>0</td><td>LG</td><td>LLM 안내 Bayesian optimization임</td></tr>
<tr><td>429</td><td><a href='https://arxiv.org/abs/2612.06907'>Revisiting the Dimension Dependence of Zeroth-Order Optimization under Hessian Trace-Norm Conditions</a></td><td>10</td><td>0</td><td>LG</td><td>zeroth-order 최적화 이론임</td></tr>
<tr><td>430</td><td><a href='https://arxiv.org/abs/2612.06913'>Lie Generation and Optimal-Depth Representation for Unnormalized Linear Attention</a></td><td>10</td><td>0</td><td>LG</td><td>linear attention 이론임</td></tr>
<tr><td>431</td><td><a href='https://arxiv.org/abs/2612.07085'>Forecasting Global Ocean Eddies with Physics-Informed Deep Learning</a></td><td>10</td><td>0</td><td>LG</td><td>물리 지식을 넣은 딥러닝으로 전 지구 해양 eddy를 예측하고 오차를 최대 57% 줄였다고 주장함. 지구과학 응용이라 로봇 관련성 없음.</td></tr>
<tr><td>432</td><td><a href='https://arxiv.org/abs/2612.07369'>Coverage as a Constraint: Learning Dual-Ascent Calibration for Conformal Quantile Forecasting</a></td><td>10</td><td>0</td><td>LG</td><td>coverage를 제약으로 둔 dual-ascent 보정으로 conformal quantile 시계열 예측을 개선함. 이론은 있으나 시계열 예측 분야 incremental이고 로봇 무관.</td></tr>
<tr><td>433</td><td><a href='https://arxiv.org/abs/2612.07429'>Hessian-Dependent Sample Complexity in Zeroth-Order Stochastic Optimization: Suboptimality of Convex-Support Sampling and Optimal Sample Complexity</a></td><td>10</td><td>0</td><td>LG</td><td>비볼록 구면 영역 샘플링 estimator로 Hessian 의존 zeroth-order 최적 sample complexity를 증명함. 순수 이론이고 로봇 응용 없음.</td></tr>
<tr><td>434</td><td><a href='https://arxiv.org/abs/2612.07490'>Cumulant Neural Networks</a></td><td>10</td><td>0</td><td>LG</td><td>4차 cumulant를 graph inductive bias로 쓰는 GNN(CUNE)을 제안하고 ECG 데이터에서 baseline을 넘음. 구조 확장 수준이고 로봇 무관.</td></tr>
<tr><td>435</td><td><a href='https://arxiv.org/abs/2612.07896'>Sparse Autoencoder Features Causally Influence Active-Site Token Predictions</a></td><td>10</td><td>0</td><td>LG</td><td>ESM-2의 SAE feature가 효소 active site 예측에 인과적으로 영향함을 ablation으로 보임. 단백질 모델 해석이고 로봇 무관.</td></tr>
<tr><td>436</td><td><a href='https://arxiv.org/abs/2612.06464'>AutoG2P: Efficient and Automated Sentence-Level Grapheme-to-Phoneme Annotation for Low-Resource Languages with Persian as a Case Study</a></td><td>10</td><td>0</td><td>NLP</td><td>페르시아어 문장 단위 G2P 데이터를 음성과 텍스트 쌍으로 자동 구축함. 저자원 언어 데이터 파이프라인이고 정량 결과가 초록에 없으며 로봇과 무관함.</td></tr>
<tr><td>437</td><td><a href='https://arxiv.org/abs/2612.07120'>Capable but Unreliable: Automated Scientific Peer Review with Consumer-Size LLMs</a></td><td>10</td><td>0</td><td>NLP</td><td>소형 LLM의 review rewrite loop 실패 양상을 분석함. 과학 글쓰기 보조 평가이고 로봇과 무관함.</td></tr>
<tr><td>438</td><td><a href='https://arxiv.org/abs/2612.07830'>Archaeo-NER-Greek: A Dataset and Benchmark for Entity Extraction in Archaeological Texts</a></td><td>10</td><td>0</td><td>NLP</td><td>현대 그리스어 고고학 문헌 1,464문장에 개체명을 달고 LLM 8종과 supervised 모델을 비교한 NER dataset임. 소규모 도메인 자원이라 임팩트와 로봇 관련성이 모두 낮음.</td></tr>
<tr><td>439</td><td><a href='https://arxiv.org/abs/2612.06838'>One-Step LSTM Beam Prediction for Vehicular mmWave Links Using SUMO Mobility Traces</a></td><td>10</td><td>0</td><td>LG</td><td>SUMO 이동 궤적으로 차량 mmWave 다음 빔을 LSTM으로 예측해 top-1 86.2%를 얻음. 표준 LSTM의 통신 응용이라 novelty가 낮고 로봇과 무관함.</td></tr>
<tr><td>440</td><td><a href='https://arxiv.org/abs/2612.07289'>Reanalysis-trainedpost-processing of AIweatherforecasts for heavy-rainfall warning incentral Viet Nam: validity horizon and hybrid strategies</a></td><td>10</td><td>0</td><td>LG</td><td>베트남 중부 호우 경보를 위해 ERA5로 학습한 PP와 GraphCast MOS를 비교하고 혼합하는 기상 후처리 연구임. 지역 응용 분석이라 로봇과 무관하고 방법론 novelty도 작음</td></tr>
<tr><td>441</td><td><a href='https://arxiv.org/abs/2612.07479'>Jev-Medical: Evaluating a System-One Model on Medical Multiple-Choice Questions</a></td><td>10</td><td>0</td><td>NLP</td><td>Jev를 MedQA, MedMCQA, 폐암 지침 시나리오에서 평가해 84.9-90.2%를 보고함. 상용 모델 평가이고 정답 보기를 &#x27;All other options are incorrect&#x27;로 바꾸면 27-35점 하락한다는 관찰 외에 새 방법이 없고 로봇과 무관함</td></tr>
<tr><td>442</td><td><a href='https://arxiv.org/abs/2612.07701'>STORM: Simplicial Topological Recurrent Models</a></td><td>9</td><td>0</td><td>LG</td><td>simplicial complex 위 recurrent 모델(STORM)로 교통·수자원 예측 오차를 최대 50% 줄임. 시공간 예측 구조 확장이고 로봇 무관.</td></tr>
<tr><td>443</td><td><a href='https://arxiv.org/abs/2612.07866'>gender-predict: An open, offline tool for inferring gender from full names, with documented error across 40 countries</a></td><td>9</td><td>0</td><td>NLP</td><td>이름에서 성별을 추정하는 오프라인 문자 단위 신경망 도구 gender-predict를 40개국 97,273명 기준으로 평가해 공개함. 사회과학용 유틸리티이며 로봇과 무관함.</td></tr>
<tr><td>444</td><td><a href='https://arxiv.org/abs/2612.07299'>Lightweight Language Models for Entity Resolution to Smart Data Models: Benchmarks across the Compute Continuum and Edge-Fog Environments</a></td><td>9</td><td>0</td><td>NLP</td><td>IoT 엔티티를 Smart Data Model에 매칭하는 소형 언어모델 46개를 엣지 장비까지 포함해 비교한 benchmark임. 파라미터 4-8B에서 정확도가 포화한다는 관찰 외에 새로운 방법이 없고 로봇과 무관함</td></tr>
<tr><td>445</td><td><a href='https://arxiv.org/abs/2612.06961'>Traffic Light Detection using Ensemble Learning by Boosting with Color-Based Data Augmentation</a></td><td>8</td><td>1</td><td>CV</td><td>신호등 개별 램프 검출을 색 기반 augmentation과 boosting ensemble로 푼 incremental 연구임. 새로운 원리 없이 특정 dataset 정확도 개선에 그쳐 낮은 점수임</td></tr>
<tr><td>446</td><td><a href='https://arxiv.org/abs/2612.07166'>3D gaussian splatting in construction - fundamentals and applications</a></td><td>8</td><td>1</td><td>3D Vision</td><td>건설 분야 3DGS 응용을 PRISMA 문헌 리뷰 74편과 사례 연구 8개로 정리한 서베이임. 새 방법이 없고 로봇 학습과 거리가 멂</td></tr>
<tr><td>447</td><td><a href='https://arxiv.org/abs/2612.06764'>GroundedPPT: From Slide Images to Editable PowerPoint via Relation-Aware Reconstruction and Render-Guided Local Refinement</a></td><td>8</td><td>0</td><td>CV</td><td>슬라이드 이미지를 편집 가능한 PPTX로 복원하는 GroundedPPT와 300장 벤치임. 문서 복원 응용이라 로봇과 무관함</td></tr>
<tr><td>448</td><td><a href='https://arxiv.org/abs/2612.06784'>F$^{2}$DFNet: Frequency Feature Decomposition and Fusion Network With Differential Feature Enhancement for Optical-SAR Oriented Object Detection</a></td><td>8</td><td>0</td><td>CV</td><td>optical-SAR 방향 객체 검출에 주파수 분해와 차분 feature 융합 모듈 3개를 쌓은 F2DFNet임. 모듈 추가형 벤치 개선이고 로봇과 무관함</td></tr>
<tr><td>449</td><td><a href='https://arxiv.org/abs/2612.06931'>Towards Non-Transferable Multimodal Large Language Models via Language-Guided Visual Nullification</a></td><td>8</td><td>0</td><td>Multimodal</td><td>비허가 도메인에서 MLLM이 작동하지 않게 하는 non-transferable learning Blindfold를 제안함. IP 보호 주제로 로봇과 무관함</td></tr>
<tr><td>450</td><td><a href='https://arxiv.org/abs/2612.07072'>RACR: Risk-Aware Critique and Revision of Soft Labels for Dynamic Facial Expression Recognition</a></td><td>8</td><td>0</td><td>CV</td><td>동적 표정 인식 soft label을 MLLM annotator와 critic으로 만들고 위험 큰 샘플만 사람이 수정하는 RACR임. annotation 워크플로 연구이고 로봇 관련성 없음</td></tr>
<tr><td>451</td><td><a href='https://arxiv.org/abs/2612.07487'>Fine-Grained Detection of Apparel Components and Accessories for Intelligent Digital Fashion Systems</a></td><td>8</td><td>0</td><td>CV</td><td>YOLOv8과 RT-DETR 의류 검출 비교, 신규성 낮음</td></tr>
<tr><td>452</td><td><a href='https://arxiv.org/abs/2612.07604'>Language-driven quantification of tumor-infiltrating lymphocytes in breast cancer whole-slide images</a></td><td>8</td><td>0</td><td>CV</td><td>병리 이미지 TIL 정량화 응용임</td></tr>
<tr><td>453</td><td><a href='https://arxiv.org/abs/2612.07663'>High Dynamic Range Video Quality Assessment: A Large Scale Benchmark Dataset and a Full-reference Method</a></td><td>8</td><td>0</td><td>CV</td><td>HDR 비디오 품질 평가 데이터셋임</td></tr>
<tr><td>454</td><td><a href='https://arxiv.org/abs/2612.07850'>Evaluating AlphaEarth Foundations for Tree Genus or Species Classification: Site Effects and Label Transfer</a></td><td>8</td><td>0</td><td>CV</td><td>나무 종 분류 평가임</td></tr>
<tr><td>455</td><td><a href='https://arxiv.org/abs/2612.06335'>Embedding Highly Localized Weather Conditions into Electricity Demand Forecasting through Deep Learning</a></td><td>8</td><td>0</td><td>LG</td><td>전력 수요 예측임</td></tr>
<tr><td>456</td><td><a href='https://arxiv.org/abs/2612.06336'>TG-PFT: A Topography-Guided Progressive Focused Transformer for Flood Map Downscaling</a></td><td>8</td><td>0</td><td>LG</td><td>홍수 지도 downscaling임</td></tr>
<tr><td>457</td><td><a href='https://arxiv.org/abs/2612.06461'>Bridging the Training-Inference Gap in Steady-State Solar Wind Neural Surrogates</a></td><td>8</td><td>0</td><td>LG</td><td>태양풍 surrogate임</td></tr>
<tr><td>458</td><td><a href='https://arxiv.org/abs/2612.06501'>SpatialCell-JEPA: do pathology foundation-model cell embeddings already encode neighborhood context?</a></td><td>8</td><td>0</td><td>CV</td><td>병리 cell embedding 분석임</td></tr>
<tr><td>459</td><td><a href='https://arxiv.org/abs/2612.06549'>Does Multi-Task Learning Work for Crystals? A Systematic Study and a Knowledge-Guided Mixture-of-Experts</a></td><td>8</td><td>0</td><td>LG</td><td>결정 물성 multi-task 연구임</td></tr>
<tr><td>460</td><td><a href='https://arxiv.org/abs/2612.06605'>CrispyDrug: A Causal Framework for Learning Shared Representations of Genetic and Chemical Perturbations</a></td><td>8</td><td>0</td><td>LG</td><td>유전 및 화학 perturbation 표현 학습임</td></tr>
<tr><td>461</td><td><a href='https://arxiv.org/abs/2612.06773'>How Anchoring Shapes Attribution in Additive Tropical-Cyclone Intensity Forecasting</a></td><td>8</td><td>0</td><td>LG</td><td>태풍 강도 예측 분석임</td></tr>
<tr><td>462</td><td><a href='https://arxiv.org/abs/2612.06801'>SEE: Size-Extrapolative Efficient Geometric Model for Structure Prediction of Amorphous Materials</a></td><td>8</td><td>0</td><td>LG</td><td>비정질 재료 구조 예측임</td></tr>
<tr><td>463</td><td><a href='https://arxiv.org/abs/2612.06820'>Beyond Isotropic Radii: Granular-Ball Clustering via Directional Quantile Support</a></td><td>8</td><td>0</td><td>LG</td><td>granular-ball 클러스터링임</td></tr>
<tr><td>464</td><td><a href='https://arxiv.org/abs/2612.06845'>On Gradient Descent with Stochastic Rounding on Fixed-Point Grids for Quadratic Objectives</a></td><td>8</td><td>0</td><td>LG</td><td>고정소수점 SGD 이론임</td></tr>
<tr><td>465</td><td><a href='https://arxiv.org/abs/2612.07043'>Metric Shift: Predicting Expensive Scientific Measurements from Cheap Ones</a></td><td>8</td><td>0</td><td>LG</td><td>과학 측정 예측임</td></tr>
<tr><td>466</td><td><a href='https://arxiv.org/abs/2612.07083'>MDFNet: Multi-Dimension Fusion of EEG Features for Auditory Spatial Attention Decoding</a></td><td>8</td><td>0</td><td>LG</td><td>EEG의 공간·주파수·시간 차원을 융합해 청각 공간 주의 방향을 디코딩하는 모델임. 두 데이터셋 baseline 개선 수준이고 로봇과 무관해 낮게 봄.</td></tr>
<tr><td>467</td><td><a href='https://arxiv.org/abs/2612.07153'>Twinkle: A Composable Training-as-a-Service Infrastructure for Multi-Tenant Post-Training</a></td><td>8</td><td>0</td><td>LG</td><td>다중 테넌트 LLM post-training을 위한 Training-as-a-Service 인프라 시스템임. 시스템 공학 기여이고 로봇 관련성 없음.</td></tr>
<tr><td>468</td><td><a href='https://arxiv.org/abs/2612.07162'>Large DRT Model: Brute-Force Deconvolution of Impedance Spectra</a></td><td>8</td><td>0</td><td>LG</td><td>합성 스펙트럼 1700만 개로 학습한 transformer로 임피던스 스펙트럼의 DRT를 추정함. 전기화학 도메인 응용이라 로봇 무관.</td></tr>
<tr><td>469</td><td><a href='https://arxiv.org/abs/2612.07352'>Embedding Metagenomes via Parameter-Efficient Fine-Tuning</a></td><td>8</td><td>0</td><td>LG</td><td>PEFT 가중치를 metagenome embedding으로 쓰는 시도임. abundance table random forest를 대부분 못 넘고 로봇 무관.</td></tr>
<tr><td>470</td><td><a href='https://arxiv.org/abs/2612.07495'>Just-in-Time Physics Adaptation: Regime-Adaptive PINNs</a></td><td>8</td><td>0</td><td>LG</td><td>task embedding으로 regime에 적응하는 physics-informed meta-learning을 PDE 벤치마크에서 평가함. 로봇과 무관한 PDE 응용임.</td></tr>
<tr><td>471</td><td><a href='https://arxiv.org/abs/2612.07552'>When Can You Trust a Jev Probability? Typed Decision Models as Measurements</a></td><td>8</td><td>0</td><td>NLP</td><td>typed decision model의 확률이 어떤 학습 목표에서 calibrated 되는지 분석함. 금융 LLM 후속 분석이고 로봇 무관.</td></tr>
<tr><td>472</td><td><a href='https://arxiv.org/abs/2612.07577'>PRISM: Rethinking the Imputation Pipeline for Irregular Multivariate Time Series Forecasting</a></td><td>8</td><td>0</td><td>LG</td><td>point process 기반 missingness sampler와 latent imputer로 불규칙 시계열 예측을 개선함. 모듈 조합 수준이고 로봇 무관.</td></tr>
<tr><td>473</td><td><a href='https://arxiv.org/abs/2612.07616'>HyFF: Atomic Foundation Models on the Speed-Accuracy Frontier</a></td><td>8</td><td>0</td><td>LG</td><td>분자·재료 시뮬레이션용 atomic foundation model 계열로 속도-정확도 frontier를 보고함. 소재 분야 성과이고 로봇 무관.</td></tr>
<tr><td>474</td><td><a href='https://arxiv.org/abs/2612.07725'>ProtoFlowTS: Retrieval-Grounded Residual Flow for Text-Conditioned Time Series Generation</a></td><td>8</td><td>0</td><td>LG</td><td>prototype 검색과 residual flow로 텍스트 조건 시계열을 생성하는 route-retrieve-refine 프레임워크임. 시계열 생성 벤치마크 개선이고 로봇 무관.</td></tr>
<tr><td>475</td><td><a href='https://arxiv.org/abs/2612.07818'>Operon-aware graph models for bacterial stress dynamics, epistasis, and cross-species benchmarking</a></td><td>8</td><td>0</td><td>LG</td><td>박테리아 유전자 발현 예측을 operon graph 모델과 JEPA 계열로 비교하는 벤치마크임. 생물 응용이고 로봇 무관.</td></tr>
<tr><td>476</td><td><a href='https://arxiv.org/abs/2612.07950'>Manifold-Weighted Neural Networks</a></td><td>8</td><td>0</td><td>LG</td><td>행렬 매니폴드 가중치 신경망의 universal approximation을 증명한 이론임. 응용 실험이 없고 로봇 무관.</td></tr>
<tr><td>477</td><td><a href='https://arxiv.org/abs/2612.06930'>Towards Updated Standards for Dictionary Examples for English Learners: An Evaluation Framework for ChatGPT-Generated Illustrative Sentences</a></td><td>8</td><td>0</td><td>NLP</td><td>ChatGPT가 만든 사전 예문의 품질을 다차원 프레임으로 평가함. 언어 교육 응용이고 정량 증거가 약하며 로봇과 무관함.</td></tr>
<tr><td>478</td><td><a href='https://arxiv.org/abs/2612.07324'>From RAGs to rich responses. Enhancing LLM reliability through retrieval-augmented generation</a></td><td>8</td><td>0</td><td>NLP</td><td>Der Spiegel 신문 코퍼스에 RAG를 적용해 역사 연구 신뢰도를 점검한 사례 보고임. 새 방법 없이 기존 RAG의 효과를 논의하는 글이라 점수가 낮음.</td></tr>
<tr><td>479</td><td><a href='https://arxiv.org/abs/2612.07298'>EventGate: Event-Triggered Refresh Scheduling for Live Counter-Strike Round-Win Probability Displays</a></td><td>8</td><td>0</td><td>LG</td><td>Counter-Strike 라운드 승률 표시를 scoreboard 변화 때만 갱신하는 EventGate 스케줄러로 모델 호출을 43.4% 줄임. esports 오버레이 서빙 최적화라 로봇과 무관하고 범위가 좁음</td></tr>
<tr><td>480</td><td><a href='https://arxiv.org/abs/2612.07373'>Demo: Intent-Driven Conversational Root Cause Analysis in Kubernetes Using LLMs and Dependency Graphs</a></td><td>8</td><td>0</td><td>LG</td><td>Kubernetes 환경에서 로그와 의존 그래프 기반 root cause를 대화형으로 찾는 3쪽짜리 demo 논문임. 시스템 시연이라 방법론 기여가 없고 로봇과 무관함</td></tr>
<tr><td>481</td><td><a href='https://arxiv.org/abs/2612.07427'>Rank-Adaptive Bayesian Tensor Decomposition via Row-Wise Approximate Message Passing</a></td><td>7</td><td>0</td><td>LG</td><td>row-wise approximate message passing으로 rank를 자동 조정하는 Bayesian CP 분해임. 신호처리 이론 논문이고 로봇 무관.</td></tr>
<tr><td>482</td><td><a href='https://arxiv.org/abs/2612.07862'>Evaluating AI Large Language Models for Multimodal Sentiment Analysis: A Brief Inter-Rater Reliability Study of Political Expressions in X</a></td><td>7</td><td>0</td><td>NLP</td><td>X의 정치 게시물 195건에 대해 ChatGPT, Claude 등 5개 LLM의 감정 분류 일치도를 본 간단한 평가 연구임. 새 방법이 없고 로봇과 무관해 가장 낮은 축임.</td></tr>
<tr><td>483</td><td><a href='https://arxiv.org/abs/2612.07453'>CM-FTL: Federated Transfer Learning for Cross-Metric Trajectory Similarity Computation in Road Networks</a></td><td>6</td><td>1</td><td>LG</td><td>도로망 궤적 유사도를 여러 metric에 대해 federated transfer로 학습함. 모듈 조합 수준이고 로봇 정책과 무관.</td></tr>
<tr><td>484</td><td><a href='https://arxiv.org/abs/2612.06804'>Faster Mask-Aware Label Assignment for YOLO Instance Segmentation without Changing a Single Bit</a></td><td>6</td><td>0</td><td>CV</td><td>Ultralytics YOLO의 mask-aware label assignment를 bit 단위로 동일한 출력으로 더 빠르게 구현함. 순수 구현 최적화 기술 보고라 연구적 새로움이 거의 없음</td></tr>
<tr><td>485</td><td><a href='https://arxiv.org/abs/2612.06935'>Improving Adversarial Transferability in Vision-Language Models through Controlled Deformation</a></td><td>6</td><td>0</td><td>CV</td><td>입력 변형 강도를 조절하는 ICLAW로 VLM 대상 적대 공격의 transferability를 높임. 공격 기법이고 로봇과 무관한 증분 연구임</td></tr>
<tr><td>486</td><td><a href='https://arxiv.org/abs/2612.07010'>RV-WSP: Forward-Only Weight Editing for Ten-Class Visual Recognition</a></td><td>6</td><td>0</td><td>Multimodal</td><td>VLM의 10개 클래스 vocabulary row만 ridge로 수정하는 forward-only weight editing임. 저자 스스로 LoRA보다 정확도가 낮거나 차이가 불확실하다고 밝힐 만큼 기여가 작고 협소한 설정이라 낮은 점수임</td></tr>
<tr><td>487</td><td><a href='https://arxiv.org/abs/2612.07257'>The Robustness of Persistent Homology Under Imputation-Induced Perturbations</a></td><td>6</td><td>0</td><td>LG</td><td>imputation이 persistent homology 요약에 주는 영향을 경험적으로 평가한 분석임. 로봇 무관하고 기여가 좁음.</td></tr>
<tr><td>488</td><td><a href='https://arxiv.org/abs/2612.07357'>OCAP: Online Collaborative Adapter Personalization for Mental-Health Monitoring</a></td><td>6</td><td>0</td><td>LG</td><td>gradient 기반 사용자 그룹핑과 adapter 병합으로 정신건강 모니터링을 온라인 개인화함. 응용 위주이고 로봇 무관.</td></tr>
<tr><td>489</td><td><a href='https://arxiv.org/abs/2612.07565'>Exact test-trial copies in motor-imagery EEG benchmarks: controlled effects on scores and decoder rankings, and a separate-run test of model selection</a></td><td>6</td><td>0</td><td>LG</td><td>motor-imagery EEG 벤치마크의 test trial 중복이 점수와 decoder 순위를 왜곡함을 통제 실험으로 보임. 평가 위생 지적이나 EEG 한정이고 로봇 무관.</td></tr>
<tr><td>490</td><td><a href='https://arxiv.org/abs/2612.07658'>Fast and accessible day-ahead electricity price forecasting with next-generation reservoir computing</a></td><td>6</td><td>0</td><td>LG</td><td>next-generation reservoir computing을 독일 전력가격 예측에 처음 적용해 학습을 120배 빠르게 함. 에너지 시장 응용이고 로봇 무관.</td></tr>
<tr><td>491</td><td><a href='https://arxiv.org/abs/2612.07726'>The Data Processing Inequality for Divergences and its Gap</a></td><td>6</td><td>0</td><td>LG</td><td>f-divergence의 data processing inequality를 convex perspective 변환으로 새로 증명하고 gap을 Bregman 적분으로 표현함. 순수 정보이론 결과이고 로봇 무관.</td></tr>
<tr><td>492</td><td><a href='https://arxiv.org/abs/2612.07865'>Transparent Where It Matters Most: Combining Interpretable and Black-Box AI for High-Stakes Decisions</a></td><td>6</td><td>0</td><td>LG</td><td>불리한 결정에만 해석 가능 모델을 요구하고 black-box가 뒤집게 하는 라우팅을 신용평가에서 시험함. 정책 성격의 응용이고 로봇 무관.</td></tr>
<tr><td>493</td><td><a href='https://arxiv.org/abs/2612.07856'>Beyond Character Recognition: A Multi-Featured Handwriting Dataset for Demographic Attribute Analysis</a></td><td>5</td><td>0</td><td>CV</td><td>필기 데이터셋임</td></tr>
<tr><td>494</td><td><a href='https://arxiv.org/abs/2612.06329'>Errata for the AutoLogi English Verifiers: Missing Global Rules, Mis-encoded Constraints, and Unsatisfiable Variants</a></td><td>5</td><td>0</td><td>NLP</td><td>벤치마크 verifier 오류 정정임</td></tr>
<tr><td>495</td><td><a href='https://arxiv.org/abs/2612.06331'>FedRACE-P: Risk-Calibrated Personalized Federated Learning for Credit Risk under Heterogeneous Bank Portfolios</a></td><td>5</td><td>0</td><td>LG</td><td>신용 위험 연합학습임</td></tr>
<tr><td>496</td><td><a href='https://arxiv.org/abs/2612.06381'>Clustering-Based Real-Time Traffic Accident Prediction with Explainable AI for Improved Risk Assessment</a></td><td>5</td><td>0</td><td>LG</td><td>교통사고 예측임</td></tr>
<tr><td>497</td><td><a href='https://arxiv.org/abs/2612.06476'>Chopper: A Merchant-Level Payment Transformer for Credit Card Fraud Detection</a></td><td>5</td><td>0</td><td>LG</td><td>카드 사기 탐지임</td></tr>
<tr><td>498</td><td><a href='https://arxiv.org/abs/2612.06608'>GOPHERS: UWB-Enabled Soil Compaction Estimation via Classical Machine Learning</a></td><td>5</td><td>0</td><td>LG</td><td>토양 압축 UWB 추정임</td></tr>
<tr><td>499</td><td><a href='https://arxiv.org/abs/2612.06695'>Conflict-Aware Neuro-Symbolic Fusion for Interpretable Multi-Omics Cancer Prognosis</a></td><td>5</td><td>0</td><td>LG</td><td>암 예후 neuro-symbolic임</td></tr>
<tr><td>500</td><td><a href='https://arxiv.org/abs/2612.06808'>ShuffleSnap: strided windowed exact reassignment for point-to-grid layout</a></td><td>5</td><td>0</td><td>LG</td><td>point-to-grid 배치 알고리즘임</td></tr>
<tr><td>501</td><td><a href='https://arxiv.org/abs/2612.06889'>Correcting Split-Sample Skill Scores for a Noisy Baseline</a></td><td>5</td><td>0</td><td>LG</td><td>skill score 보정 통계임</td></tr>
<tr><td>502</td><td><a href='https://arxiv.org/abs/2612.06905'>NovaRank: A Cross-Attention Model for Zero-Shot Disease-Gene Prioritization</a></td><td>5</td><td>0</td><td>LG</td><td>질병 유전자 우선순위임</td></tr>
<tr><td>503</td><td><a href='https://arxiv.org/abs/2612.06947'>Fair Multi-Dimensional Classification</a></td><td>5</td><td>0</td><td>LG</td><td>공정 다차원 분류임</td></tr>
<tr><td>504</td><td><a href='https://arxiv.org/abs/2612.06984'>MoDE: An Interpretable Multimodal Dynamic Emulator for Hashimoto Thyroiditis Diagnosis</a></td><td>5</td><td>0</td><td>LG</td><td>갑상선염 진단임</td></tr>
<tr><td>505</td><td><a href='https://arxiv.org/abs/2612.07058'>Taxonomic and Spatial Geometry in Phytoplankton Monitoring Data</a></td><td>5</td><td>0</td><td>LG</td><td>플랑크톤 데이터 기하임</td></tr>
<tr><td>506</td><td><a href='https://arxiv.org/abs/2612.07070'>Uncertainty-Aware Heterogeneous Graph Learning for Spatial Transcriptomics Prediction from Histology</a></td><td>5</td><td>0</td><td>CV</td><td>공간 전사체 예측임</td></tr>
<tr><td>507</td><td><a href='https://arxiv.org/abs/2612.07096'>Machine learning aided material design, A deterministic and bayesian algorithm fusion</a></td><td>5</td><td>0</td><td>LG</td><td>불확실성 인지 surrogate로 소재 설계를 돕는 논문 모음 학위논문 요약임. 새 방법 제안이 아니고 로봇과 무관함.</td></tr>
<tr><td>508</td><td><a href='https://arxiv.org/abs/2612.07148'>FinJev: A System One Model for Multi-Task Financial Risk Scoring</a></td><td>5</td><td>0</td><td>NLP</td><td>금융 위험 점수용 LLM을 31개 과제 벤치마크로 multi-task fine-tuning한 응용임. 데이터셋 특화 fine-tuning 위주이고 로봇 무관.</td></tr>
<tr><td>509</td><td><a href='https://arxiv.org/abs/2612.07475'>Robust LSTM Forecasting through Iterative Outlier Cleaning</a></td><td>5</td><td>0</td><td>LG</td><td>median 표준화와 Huber loss, 반복 outlier 제거를 붙인 robust LSTM 예측임. 단순한 보강이라 novelty 낮고 로봇 무관.</td></tr>
<tr><td>510</td><td><a href='https://arxiv.org/abs/2612.07891'>Distributionally Robust Quantum Kernel Learning under Finite-Shot Measurements</a></td><td>5</td><td>0</td><td>CV</td><td>양자 kernel과 distributionally robust SVM을 결합해 의료영상 분류 이론 보증을 줌. 로봇 무관하고 실용성이 낮음.</td></tr>
<tr><td>511</td><td><a href='https://arxiv.org/abs/2612.07152'>Machine learning applications in breast cancer prediction using mammography</a></td><td>3</td><td>0</td><td>CV</td><td>유방 촬영술 암 예측 머신러닝 방법의 리뷰 및 재현성 논의임. 새로운 방법이 없고 로봇 무관임</td></tr>
</tbody></table>

</details>
