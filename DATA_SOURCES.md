# 과학 데이터·이론 출처

발표용 요약이다. 자료별 적용 파일과 이용 조건은 [외부 자료 목록](THIRD_PARTY_NOTICES.md)에서 확인할 수 있다.

기준표 건수는 JSON의 비교 행 수다. EditMode 건수는 소스의 Test·TestCase 선언 수다. 여러 엔진이 공유하는 테스트와 자료는 중복 합산하지 않는다. 기존 전체 검증 기록은 [PROGRESS.md](PROGRESS.md)에 남아 있다.

## 원자·핵

| 자료·이론 | 적용 | 출처 |
| --- | --- | --- |
| NIST Atomic Spectra Database / NNDC NuDat | 방출선·핵종 반감기 | <https://physics.nist.gov/PhysRefData/ASD/lines_form.html> · <https://www.nndc.bnl.gov/nudat3/> |
| Michaelson (1977) | 일함수 | <https://doi.org/10.1063/1.323539> |
| CODATA / 양자 및 상대론 이론 | 보어 모형·상자 속 입자·콤프턴 산란 | <https://physics.nist.gov/cuu/Constants/> |

| 엔진 | 검증 기준 | 기준표·테스트 수 |
| --- | --- | --- |
| Atomic | 반감기·수소 분광·광전 효과 | [atomic_nuclear.json](Docs/Prep/stage8h/reference_cases/atomic_nuclear.json) · 127개 |
| Quantum | 보어 모형·상자 속 입자·콤프턴 산란 | [quantum.json](Docs/Prep/stage8m/reference_cases/quantum.json) · 50개 |

## 화학

| 자료·이론 | 적용 | 출처 |
| --- | --- | --- |
| CIAAW / IUPAC | 원자량과 원소 | <https://ciaaw.org/atomic-weights.htm> · <https://iupac.org/what-we-do/periodic-table-of-elements/> |
| NIST Chemistry WebBook / IAPWS | 열화학·물성·물과 얼음의 상평형 | <https://webbook.nist.gov/chemistry/> · <https://iapws.org/technical-guidance/release/MeltSub> |
| Kennedy & Kennedy (1976) | 흑연–다이아몬드 상경계 | <https://doi.org/10.1029/JB081i014p02467> |
| CRC Handbook of Chemistry and Physics | 표준 전위·용해도곱 및 평형 상수 | 판·URL 확인 필요 |

| 엔진 | 검증 기준 | 기준표·테스트 수 |
| --- | --- | --- |
| ChemSweep | 산·염기·용해도·화학 평형 | [chem_sweep.json](Docs/Prep/stage8n/reference_cases/chem_sweep.json) · 48개 |
| ClassroomMatter | 수업용 물질 모형과 상변화 | [classroom_matter.json](Docs/Prep/stage8o/reference_cases/classroom_matter.json) · 40개 |
| Electrochem | 표준 전위차·네른스트·패러데이 | [electrochem.json](Docs/Prep/stage8k/reference_cases/electrochem.json) · 74개 |
| Fluid | 부피·물질량 보존 및 용액 혼합 | [FluidEngineTests](Assets/OmniLab/Tests/EditMode/FluidEngineTests.cs) · 정적 선언 6개 |
| Particle | 확산 및 입자 모형 | [ParticleEngineTests](Assets/OmniLab/Tests/EditMode/ParticleEngineTests.cs) · 정적 선언 4개 |
| Phase | 상경계·클라우지우스–클라페이론 | [PhaseEngineTests](Assets/OmniLab/Tests/EditMode/PhaseEngineTests.cs) · 정적 선언 10개 |
| Reaction | 화학량론·반응열·속도식 | [ReactionEngineTests](Assets/OmniLab/Tests/EditMode/ReactionEngineTests.cs) · 정적 선언 7개 |
| Safety | 위험 조건과 결과 이벤트 | [SafetyTests](Assets/OmniLab/Tests/EditMode/SafetyTests.cs) · 정적 선언 4개 |
| Separation | 크로마토그래피·분리 모델 | [EditMode](Assets/OmniLab/Tests/EditMode/) · 독립 건수 미확정 |

## 물리

| 자료·이론 | 적용 | 출처 |
| --- | --- | --- |
| NIST CODATA / OpenStax University Physics | SI 상수, 역학·열역학·광학·전기와 자기 | <https://physics.nist.gov/cuu/Constants/> · <https://openstax.org/books/university-physics-volume-3/pages/2-8-microscopes-and-telescopes> |
| Malitson (1965) / Ciddor (1996) | 굴절률과 분산 | <https://doi.org/10.1364/JOSA.55.001205> · <https://doi.org/10.1364/AO.35.001566> |

| 엔진 | 검증 기준 | 기준표·테스트 수 |
| --- | --- | --- |
| Acoustics | 줄의 정상파·배음 | [AcousticsEngineTests](Assets/OmniLab/Tests/EditMode/AcousticsEngineTests.cs) · 정적 선언 14개 |
| Circuit | 옴·키르히호프·RC | [CircuitEngineTests](Assets/OmniLab/Tests/EditMode/CircuitEngineTests.cs) · 정적 선언 6개 |
| CompoundOptics | 두 렌즈의 근축 광선 | [models.json](Docs/Prep/stage8p/reference_cases/models.json) · 16개 |
| Em | 전자기 유도·패러데이 법칙 | [EmEngineTests](Assets/OmniLab/Tests/EditMode/EmEngineTests.cs) · 정적 선언 7개 |
| FieldLab | 전기장·자기장과 유도 | [field_lab.json](Docs/Prep/stage8o/reference_cases/field_lab.json) · 64개 |
| Fluid2 | 베르누이·점성 관로·모세관 | [fluid2.json](Docs/Prep/stage8l/reference_cases/fluid2.json) · 50개 |
| Heat | 뉴턴 냉각·비열·잠열 | [HeatEngineTests](Assets/OmniLab/Tests/EditMode/HeatEngineTests.cs) · 정적 선언 6개 |
| Instruments | 포토게이트 통과 시각·속도 | [PhotogateTests](Assets/OmniLab/Tests/EditMode/PhotogateTests.cs) · 정적 선언 3개 |
| Machine | 토크·기어비·기계적 이득 | [machine.json](Docs/Prep/stage8o/reference_cases/machine.json) · 56개 |
| Magnet2 | 전류 자기장·로런츠 힘·홀 효과 | [magnet2.json](Docs/Prep/stage8l/reference_cases/magnet2.json) · 40개 |
| Materials | 정역학·열·전기 재료 모형 | [atomic_nuclear.json](Docs/Prep/stage8h/reference_cases/atomic_nuclear.json) · 29개 |
| Mech2 | 힘·토크 평형·구름·회전 | [mech2.json](Docs/Prep/stage8l/reference_cases/mech2.json) · 40개 |
| OpticalModels | 거울·렌즈·기하 광학 | [optical_models.json](Docs/Prep/stage8o/reference_cases/optical_models.json) · 48개 |
| Optics | 스넬 법칙·렌즈·회절 | [OpticsEngineTests](Assets/OmniLab/Tests/EditMode/OpticsEngineTests.cs) · 정적 선언 20개 |
| Oscillation | 소각·비선형 단진자 및 용수철 주기 | [OscillationEngineTests](Assets/OmniLab/Tests/EditMode/OscillationEngineTests.cs) · 정적 선언 17개 |
| PhysicsLab | 교과 실험의 해석식·측정량 | [TheoryColumnTests](Assets/OmniLab/Tests/EditMode/TheoryColumnTests.cs) · 정적 선언 4개 |
| Relativity | 로런츠 변환·적색편이·빛 휨 | [relativity.json](Docs/Prep/stage8l/reference_cases/relativity.json) · 40개 |
| Rigidbody | 포물선·1차원 충돌 운동량 | [ProjectileTests](Assets/OmniLab/Tests/EditMode/ProjectileTests.cs) · [CollisionTests](Assets/OmniLab/Tests/EditMode/CollisionTests.cs) · 정적 선언 19개 |
| Thermo | 열기관·단열·복사 | [thermo.json](Docs/Prep/stage8l/reference_cases/thermo.json) · 40개 |
| WaveSweep | 중첩·정상파·파동 전파 | [wave_sweep.json](Docs/Prep/stage8n/reference_cases/wave_sweep.json) · 56개 |

## 지구·기상

| 자료·이론 | 적용 | 출처 |
| --- | --- | --- |
| 기상청 기상자료개방포털 | 여수 ASOS 168 평년값, 해안 모형 경계 조건 | <https://data.kma.go.kr/> |
| PREM / USGS | 지구 내부 파속과 지질·판 구조 | <https://doi.org/10.1016/0031-9201(81)90046-7> · <https://pubs.usgs.gov/gip/dynamic/Pangaea.html> |
| NOAA / Ferguson & Church (2004) | 장파 전파·퇴적물 침강 | <https://www.noaa.gov/jetstream/tsunamis/tsunami-propagation> · <https://doi.org/10.1306/051204740933> |

| 엔진 | 검증 기준 | 기준표·테스트 수 |
| --- | --- | --- |
| Atmosphere | 표준 대기·이슬점·구름·조석·태양 고도 | [earth_system.json](Docs/Prep/stage8h/reference_cases/earth_system.json) · 129개 |
| CoastProcesses | 장파·침강·용승 | [models.json](Docs/Prep/stage8p/reference_cases/models.json) · 48개 |
| EarthClassroom | 지구 모형·열과 대기의 교과 기준 | [earth_classroom.json](Docs/Prep/stage8o/reference_cases/earth_classroom.json) · 40개 |
| EarthSweep | 기후·대기·지표 모형 | [earth_sweep.json](Docs/Prep/stage8n/reference_cases/earth_sweep.json) · 56개 |
| Geology | 지층·판 이동·암석 순환 | [geology.json](Docs/Prep/stage8m/reference_cases/geology.json) · 50개 |
| Wave | 파선 이동 시간·P파 암영대 | [WaveEngineTests](Assets/OmniLab/Tests/EditMode/WaveEngineTests.cs) · 정적 선언 8개 |

## 천문

| 자료·이론 | 적용 | 출처 |
| --- | --- | --- |
| JPL Solar System Dynamics / USNO | 태양계 궤도·항성시·고도와 방위 | <https://ssd.jpl.nasa.gov/planets/approx_pos.html> · <https://aa.usno.navy.mil/faq/GAST> |
| HYG Database v4.1 / CDS SIMBAD | 밝은 별 179개와 대표 별 좌표 교차 대조 | <https://github.com/astronexus/HYG-Database/tree/main/hyg/CURRENT> · <https://simbad.cds.unistra.fr/simbad/sim-id?Ident=Sirius> |

| 엔진 | 검증 기준 | 기준표·테스트 수 |
| --- | --- | --- |
| Astro | 천구 변환·항성 물리·허블·케플러 | [astronomy.json](Docs/Prep/stage8k/reference_cases/astronomy.json) · 112개 |
| Orbit | 케플러 제3법칙·에너지 보존·달 위상 | [OrbitEngineTests](Assets/OmniLab/Tests/EditMode/OrbitEngineTests.cs) · 정적 선언 11개 |
| OrbitSweep | 천체 궤도·겉보기 운동 | [orbit_sweep.json](Docs/Prep/stage8n/reference_cases/orbit_sweep.json) · 48개 |

## 생명

| 자료·이론 | 적용 | 출처 |
| --- | --- | --- |
| OpenStax Biology 2e / Anatomy and Physiology 2e | 세포·효소·광합성·개체군·생리 | <https://openstax.org/books/biology-2e/pages/5-2-passive-transport> · <https://openstax.org/books/anatomy-and-physiology-2e/pages/20-4-homeostatic-regulation-of-the-vascular-system> |
| NetLogo Wolf Sheep Predation / Lehninger Principles of Biochemistry | 포식자–피식자 규칙·카탈레이스 참고값 | <https://ccl.northwestern.edu/netlogo/models/WolfSheepPredation> |

| 엔진 | 검증 기준 | 기준표·테스트 수 |
| --- | --- | --- |
| Agent | 포식자–피식자 모형·시드 재현 | [AgentEngineTests](Assets/OmniLab/Tests/EditMode/AgentEngineTests.cs) · 정적 선언 5개 |
| Genetics | 멘델 분리·독립 유전 비율 | [GeneticsEngineTests](Assets/OmniLab/Tests/EditMode/GeneticsEngineTests.cs) · 정적 선언 9개 |
| Life | 삼투·효소·개체군·유전 빈도 | [life_sciences.json](Docs/Prep/stage8h/reference_cases/life_sciences.json) · 121개 |
| Life2 | 세포 분열·유전 카드·생리·전기영동 | [life2.json](Docs/Prep/stage8m/reference_cases/life2.json) · 40개 |

## 기체 시약·유기·생화학 경로(9-B)

| 자료·이론 | 적용 | 출처 |
| --- | --- | --- |
| R. Sander, Compilation of Henry's law constants (version 4.0) for water as solvent, Atmos. Chem. Phys. 15, 4399–4981 (2015) | 기체 7종 헨리 상수(불어넣기 포화·수상 치환 모이는 비율·암모니아 분수) | <https://doi.org/10.5194/acp-15-4399-2015> |
| CRC Handbook of Chemistry and Physics 97판 / NIST Chemistry WebBook | 질소·아르곤·헬륨·유지·비누·엿당 물성, 수산화 칼슘 용해도(석회수) | <https://webbook.nist.gov/chemistry/> |
| Wagman et al.(1982) NBS 화학 열역학 표 | 석회수·탄산·발효·광합성 반응열, 합성 판정 ΔG | (thermo.json과 같은 표) |
| BRENDA EC 3.2.1.1(α-아밀레이스)·EC 3.2.1.26(인버테이스) | 효소 분자량·Km·최적 pH(교육용 kcat은 추정, 반응 notes) | <https://www.brenda-enzymes.org/> |
| Goldberg, Tewari et al.(1989) J. Phys. Chem. Ref. Data 18, 809 | 수크로스 가수 분해 반응열 | <https://doi.org/10.1063/1.555831> |
| Walker(1998) Yeast Physiology and Biotechnology | 효모 발효 속도·최적 온도(효모 = 효소 단위 모형) | Wiley |
| Benedict(1909) J. Biol. Chem. 5, 485 / Lehninger 7판 | 베네딕트 반응(환원당), 아이오딘-녹말 반응 | — |
| Fischer 에스터화 평형(K ≈ 4) / Clayden, Organic Chemistry 2판 | 에스터화 정·역 반응, 비누화 | — |
| 교과서 대표 실험(화학Ⅰ·Ⅱ, 생명과학Ⅰ, 통합과학) | 기체 포집·석회수·암모니아 분수·불씨·녹말 소화·설탕 가수 분해·광합성·발효·에스터화·비누화 실험 구성과 검출 문턱 | — |

| 엔진 | 검증 기준 | 기준표·테스트 수 |
| --- | --- | --- |
| Fluid(기체) | 포집 부피 = nRT/P(1 %), 실린더 압력 = nRT/V, 헨리 포화, 보존, 불씨 문턱 | [GasReagentTests](Assets/OmniLab/Tests/EditMode/GasReagentTests.cs) |
| Reaction(조건·검출) | 조건 빠지면 진행 안 함 + 이유, 효소 초기 속도 = 미카엘리스-멘텐(3 %), 산 가수 분해 = 1차 해석해(2 %), 에스터화 K = 4(5 %), 광합성 ∝ 빛 | [OrganicPathwayTests](Assets/OmniLab/Tests/EditMode/OrganicPathwayTests.cs) |
| Reaction inference(합성 판정) | 원소 → 포도당·암모니아 = 속도론적으로 막힘(ΔG < 0), ΔG > 0 = 열역학적으로 불가능 | [SynthesisVerdictTests](Assets/OmniLab/Tests/EditMode/SynthesisVerdictTests.cs) |
| 9-B 실험 10개 | 검증·결정성·스냅샷·핵심 결과 | [Stage9BExperimentsTests](Assets/OmniLab/Tests/EditMode/Stage9BExperimentsTests.cs) |

## 인체·생리·물질·파동 경계 모형(9-C)

기준값은 아래 공개 자료의 이론식을 모형 가정 아래 Python으로 다시 계산한 값이다(Docs/Prep/stage9c/reference_cases/generate.py). 원문 텍스트·그림·데이터 사본은 넣지 않았다. 박출량·혈관 저항·확산 용량·여과 계수·재흡수율, 고무·복합재 탄성률, 격자면 간격, 반도체 상태 밀도는 교육용 가상 초깃값이다. 확인일 2026-11-30.

| 자료·이론 | 적용 | 출처 |
| --- | --- | --- |
| OpenStax Anatomy and Physiology 20.2 혈류·혈압·저항 | 평균 압력차 = 심박출량 × 전신 혈관 저항 | <https://openstax.org/books/anatomy-and-physiology/pages/20-2-blood-flow-blood-pressure-and-resistance> |
| OpenStax Biology 2e 39.1 기체 교환 | 폐포 산소 교환량 ∝ 분압 차 | <https://openstax.org/books/biology-2e/pages/39-1-systems-of-gas-exchange> |
| OpenStax Biology 41.2 콩팥 | 여과량 = 여과 계수 × 순여과압, 재흡수·배설 물질 수지 | <https://openstax.org/books/biology/pages/41-2-the-kidneys-and-osmoregulatory-organs> |
| OpenStax Biology 2e 5.2·5.3 수동·능동 수송 | 촉진 확산 포화식, Na⁺/K⁺ 펌프 3:2 화학량론 | <https://openstax.org/books/biology-2e/pages/5-2-passive-transport> · <https://openstax.org/books/biology-2e/pages/5-3-active-transport> |
| 섀넌 엔트로피 정의, 린데만 10 % 전달 규칙, 일차 완화(체온 되먹임), 반사 이동 시간 | 다양성 지수·에너지 피라미드·체온·반사 지연 | 교과 정의 |
| Watson & Crick(1953) Nature 171, 737 | B형 DNA 염기쌍 간격 0.34 nm(나선 길이) | <https://doi.org/10.1038/171737a0> |
| OpenStax Chemistry 2e 10.6 결정 격자 | 단순·체심·면심 입방 충전율 | <https://openstax.org/books/chemistry-2e/pages/10-6-lattice-structures-in-crystalline-solids> |
| OpenStax University Physics 3 4.6 X선 회절 | 브래그 조건 mλ = 2d sin θ | <https://openstax.org/books/university-physics-volume-3/pages/4-6-x-ray-diffraction> |
| Sandia Sierra/SM 네오후크 모형 | 고무 공칭 응력 μ(λ − λ⁻²) | <https://www.sandia.gov/files/sierra/SM_LAME_5_26/main/models/neo_hookean.html> |
| NIST CODATA 2018 | 볼츠만 상수·전자볼트(진성 반도체 열 활성화 인자) | <https://pml.nist.gov/cuu/pdf/wall_2018.pdf> |
| OpenStax University Physics 1 16.5 간섭, University Physics 3 4.2 단일 슬릿 | 반사·굴절(스넬)·두 파 간섭·첫 최소 각·가우스 펄스 | <https://openstax.org/books/university-physics-volume-1/pages/16-5-interference-of-waves> · <https://openstax.org/books/university-physics-volume-3/pages/4-2-intensity-in-single-slit-diffraction> |

| 엔진 | 검증 기준 | 기준표·테스트 수 |
| --- | --- | --- |
| Life3 | 순환·호흡·여과·막 수송·다양성·체온·반사·피라미드·DNA 길이(상대 1 % 이내, 실제 최대 6.7 × 10⁻¹⁶) | [life3.json](Docs/Prep/stage9c/reference_cases/life3.json) · 100개 |
| Materials2 | 충전율·브래그 각·고무 응력·혼합 법칙·반도체 활성화 인자 | [materials2.json](Docs/Prep/stage9c/reference_cases/materials2.json) · 50개 |
| Wave9C | 반사·굴절·간섭·회절·펄스 | [wave9c.json](Docs/Prep/stage9c/reference_cases/wave9c.json) · 50개 |
| 9-C 실험 20개 | 검증·결정성·스냅샷·가이드 checkpoint | [Stage9CTests](Assets/OmniLab/Tests/EditMode/Stage9CTests.cs) · [EngineDraftExperimentsTests](Assets/OmniLab/Tests/EditMode/EngineDraftExperimentsTests.cs) |
