# Quadruped MoE-CTS Locomotion

**[English](#english) | [한국어](#한국어)**

A reinforcement-learning walking policy for a 52 kg in-house quadruped robot, trained in simulation and run on the real robot.

52 kg급 자체 제작 4족 로봇의 강화학습 보행 정책입니다. 시뮬레이션에서 학습해 실제 로봇에서 실행했습니다.

| Real robot (final version) / 실기 (최종 버전) | MuJoCo sim2sim | Beta robot / 베타 로봇 |
|:---:|:---:|:---:|
| <img src="media/s92d_real.gif" width="280"> | <img src="media/sim2sim.gif" width="280"> | <img src="media/beta_robot.gif" width="280"> |
| [full video 1:55](video/s92d_real.mp4) | [full video 0:30](video/sim2sim.mp4) | [full video 0:23](video/beta_robot.mp4) |

## English

### Overview

| | |
|---|---|
| Robot | 52 kg quadruped, 12 actuated joints (hip roll, hip pitch, knee per leg) |
| Policy | Blind proprioceptive policy: 10-frame history of IMU, command, joint states and previous action (450-D) → 12 joint targets |
| Control | Policy 50 Hz, joint PD 200 Hz |
| Method | MoE-CTS (mixture-of-experts concurrent teacher–student), PPO, IsaacLab with 4096 parallel robots |
| Verification | MuJoCo sim2sim with a 304-condition test set, then real-robot tests |
| Task | Flat-ground trotting: forward/lateral velocity and yaw-rate commands, standing still |

### Process

1. **Robot model.** Converted the CAD-based URDF to IsaacLab (USD) and MuJoCo (MJCF).
   Replaced 116 mesh colliders with 32 primitive shapes so contacts behave the same in both simulators.
2. **Base policy.** Trained a MoE-CTS policy from scratch.
   The teacher also sees simulator-only state such as contact forces and friction.
   The student sees only on-board sensors and learns from the teacher at the same time, so it can run on the robot.
3. **Gait shaping (about 60 versions, 1 hour each).** Each version continued from the previous one's final checkpoint.
   After every version we ran it in MuJoCo, measured the gait and changed one or two reward terms.
   Main topics, in order:
   - trot rhythm instead of pronking
   - small yaw commands
   - stance width
   - soft landings and less body bounce
   - no foot re-lifts when stopped
   - heading hold
   - torque use
4. **First real-robot test, finding the gap.** The first real-robot run walked but swayed more than in simulation.
   Adding about 40 ms of command delay in MuJoCo reproduced the real behavior.
   Training then added latency randomization (action 0–60 ms, sensor 0–20 ms).
5. **S80d, real test (2026-12-03).** Added swing-height and landing terms. The robot walked without falls and landed quietly.
   The cadence matched the 40 ms-latency simulation (1.55 Hz real vs 1.52 Hz sim).
   A small foot slip was still visible.
6. **S92d, real test (2026-12-07).** Added randomization of:
   - foot friction (0.4–1.0)
   - joint friction and armature
   - payload (−1 to +10 kg)
   - body center of mass
   - wider latency (15–50 ms)

   Randomizing motor gains hurt forward tracking, so it was left out.
   A speed-deficit penalty restored tracking at higher commands.
   **The foot slip was gone on the real robot.** This is the final version.

### Results

Two versions passed real-robot tests. Both use the same inputs, outputs and PD gains, so the robot can switch between them by replacing the policy file.

| | S80d | **S92d (final)** |
|---|---|---|
| Real-robot test | 2026-12-03: no falls, quiet landings, slight foot slip | 2026-12-07: **no foot slip**, best overall |
| Limitation | Larger yaw wobble on the robot than in simulation | Does not reach a 1 m/s command (levels off near 0.75 m/s) |

MuJoCo, 40 ms policy latency (close to the real robot):

| Metric | S80d | S92d |
|---|---|---|
| Falls in 304 test conditions | 0 | 0 |
| Velocity tracking error (RMSE), low speed / all | **0.044 / 0.055 m/s** | 0.073 / 0.083 m/s |
| Actual speed for 0.2 / 0.4 / 0.8 m/s commands | 0.20 / 0.40 / 0.68 | 0.18 / 0.43 / **0.73** |
| Heading error while walking straight (p95) | 6.8° | 6.6° |
| Mechanical power | 90 W | **76 W** |
| With 10 kg payload: RMSE / heading p95 / power | 0.100 / 12.6° / 108 W | **0.079 / 5.7° / 92 W** |

### What we learned

- **Latency was the main sim-to-real gap.** About 40 ms of delay explained most of the difference between simulation and the real robot. Training with latency randomization fixed it.
- **Contact randomization removed foot slip.** MuJoCo numbers favored S80d on slippery floors, but on the real robot S92d slipped less.
- **Too much randomization costs tracking.** Motor-gain randomization made the robot stop following forward commands, so it was removed.
- **Small, single-change iterations worked.** We changed one or two reward terms per version and checked each one in a fixed MuJoCo test set. This made regressions easy to find.

### Tools

IsaacLab 6.1 / Isaac Sim 6.0, PyTorch, RSL-RL (PPO), MuJoCo 3.9 (Rust server + Python client).
The MoE-CTS learning code is adapted from [go2_rl_robotlab](https://github.com/wertyuilife2/go2_rl_robotlab).

This repository shows the process and results only. Training code, robot model files and policy weights are not included.

## 한국어

### 개요

| | |
|---|---|
| 로봇 | 52 kg 4족 로봇, 구동 관절 12개 (다리마다 hip roll, hip pitch, knee) |
| 정책 | 외부 센서 없이 고유수용 감각만 사용. IMU, 명령, 관절 상태, 이전 action의 10프레임 기록(450차원) → 관절 목표 12개 |
| 제어 주기 | 정책 50 Hz, 관절 PD 200 Hz |
| 방법 | MoE-CTS(Mixture-of-Experts 동시 Teacher–Student), PPO, IsaacLab에서 로봇 4096대 병렬 학습 |
| 검증 | MuJoCo sim2sim 304조건 테스트 후 실기 시험 |
| 과제 | 평지 트롯 보행: 전후·좌우 속도와 회전 속도 명령, 정지 |

### 진행 과정

1. **로봇 모델.** CAD 기반 URDF를 IsaacLab(USD)과 MuJoCo(MJCF)로 변환했습니다. 메시 충돌체 116개를 primitive 32개로 바꿔 두 시뮬레이터의 접촉이 같게 했습니다.
2. **기본 정책.** MoE-CTS 정책을 처음부터 학습했습니다. Teacher는 접촉력, 마찰처럼 시뮬레이터에서만 알 수 있는 정보도 봅니다. Student는 로봇에 달린 센서 정보만 보면서 Teacher에게 동시에 배우므로 실기에서 실행할 수 있습니다.
3. **보행 다듬기 (약 60개 버전, 버전당 1시간).** 각 버전은 직전 버전의 마지막 체크포인트에서 이어 학습했습니다. 버전마다 MuJoCo에서 보행을 측정하고 보상 항목을 한두 개 바꿨습니다. 다룬 순서대로 주제는 다음과 같습니다.
   - 깡충 뛰기(pronk) 대신 트롯 리듬
   - 작은 회전 명령
   - 보폭 너비
   - 부드러운 착지와 몸통 흔들림 감소
   - 정지 중 발 다시 들기 제거
   - 방향 유지
   - 토크 사용량
4. **첫 실기 시험과 차이 분석.** 첫 실기에서 걷기는 했지만 시뮬보다 많이 흔들렸습니다. MuJoCo에 명령 지연 약 40 ms를 넣자 실기 동작이 그대로 재현됐습니다. 그래서 학습에 지연 랜덤화(action 0–60 ms, 센서 0–20 ms)를 넣었습니다.
5. **S80d 실기 (2026-12-03).** 발 들기 높이와 착지 보상을 더했습니다. 넘어짐 없이 걸었고 착지가 조용했습니다. 걸음 주기도 40 ms 지연 시뮬과 같았습니다(실기 1.55 Hz, 시뮬 1.52 Hz). 다만 발이 조금 미끄러졌습니다.
6. **S92d 실기 (2026-12-07).** 다음 항목의 랜덤화를 더했습니다.
   - 발 마찰 (0.4–1.0)
   - 관절 마찰, armature
   - 페이로드 (−1–+10 kg)
   - 몸통 무게중심
   - 더 넓은 지연 범위 (15–50 ms)

   모터 게인 랜덤화는 전진 추종을 망가뜨려서 뺐습니다. 높은 속도 명령에서는 속도 부족 벌점을 더해 추종을 되살렸습니다. **실기에서 발 미끄러짐이 사라졌고**, 이 버전이 최종 버전입니다.

### 결과

두 버전이 실기 시험을 통과했습니다. 입력, 출력, PD 게인이 같아서 정책 파일만 바꾸면 실기에서 교체할 수 있습니다.

| | S80d | **S92d (최종)** |
|---|---|---|
| 실기 시험 | 2026-12-03: 넘어짐 없음, 조용한 착지, 약간의 발 미끄러짐 | 2026-12-07: **발 미끄러짐 없음**, 가장 좋은 결과 |
| 한계 | 실기에서 직진 중 좌우 흔들림이 시뮬보다 큼 | 1 m/s 명령을 따라가지 못함 (약 0.75 m/s에서 멈춤) |

MuJoCo, 정책 지연 40 ms (실기와 비슷한 조건):

| 항목 | S80d | S92d |
|---|---|---|
| 304개 테스트 조건 중 넘어짐 | 0 | 0 |
| 속도 추종 오차(RMSE), 저속 / 전체 | **0.044 / 0.055 m/s** | 0.073 / 0.083 m/s |
| 0.2 / 0.4 / 0.8 m/s 명령에서 실제 속도 | 0.20 / 0.40 / 0.68 | 0.18 / 0.43 / **0.73** |
| 직진 중 방향 오차 (p95) | 6.8° | 6.6° |
| 기계 전력 | 90 W | **76 W** |
| 10 kg 페이로드: RMSE / 방향 오차 p95 / 전력 | 0.100 / 12.6° / 108 W | **0.079 / 5.7° / 92 W** |

### 배운 점

- **sim-to-real 차이의 주원인은 지연이었습니다.** 약 40 ms 지연으로 시뮬과 실기의 차이 대부분이 설명됐고, 지연 랜덤화로 해결했습니다.
- **접촉 랜덤화로 발 미끄러짐이 사라졌습니다.** MuJoCo 수치로는 미끄러운 바닥에서 S80d가 나았지만, 실기에서는 S92d가 덜 미끄러졌습니다.
- **랜덤화가 지나치면 추종이 떨어집니다.** 모터 게인 랜덤화를 넣자 전진 명령을 따라가지 못해서 뺐습니다.
- **작게 바꾸고 매번 확인하는 방식이 잘 맞았습니다.** 버전마다 보상 항목을 한두 개만 바꾸고 같은 MuJoCo 테스트로 확인해서, 성능이 나빠지면 원인을 바로 찾을 수 있었습니다.

### 사용 도구

IsaacLab 6.1 / Isaac Sim 6.0, PyTorch, RSL-RL (PPO), MuJoCo 3.9 (Rust 서버 + Python 클라이언트).
MoE-CTS 학습 코드는 [go2_rl_robotlab](https://github.com/wertyuilife2/go2_rl_robotlab)을 바탕으로 했습니다.

이 저장소는 진행 과정과 결과만 보여 줍니다. 학습 코드, 로봇 모델 파일, 정책 가중치는 포함하지 않습니다.
