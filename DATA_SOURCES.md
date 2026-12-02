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

## 유전·생태 흐름·물질 응답·파형·에너지 평형 모형(9-D)

기준값은 아래 공개 자료의 원리·식을 모형 가정 아래 다시 계산한 값이다(Docs/Prep/stage9d/reference_cases/cases.json, 대표 계산은 Sources.md). 원문 텍스트·그림·데이터 사본은 넣지 않았다. 반응은 물질 정체를 부여하지 않은 가상 A/B 모형이고, 용해도·휘발도·쌍극자·항복 응력·생산량·교환 상수·궤도 값은 교육용 가상 입력이다. 확인일 2026-12-01.

| 현상 | 적용 | 출처 |
| --- | --- | --- |
| 감수 분열의 염색체 비분리 | 이론식만 참고해 자체 재계산 | [OpenStax biology-2e](https://openstax.org/books/biology-2e/pages/13-2-chromosomal-basis-of-inherited-disorders) |
| 연관 유전과 재조합 | 이론식만 참고해 자체 재계산 | [OpenStax biology-2e](https://openstax.org/books/biology-2e/pages/13-1-chromosomal-theory-and-genetic-linkage) |
| 공동 우성 | 이론식만 참고해 자체 재계산 | [OpenStax biology-2e](https://openstax.org/books/biology-2e/pages/12-2-characteristics-and-traits) |
| 불완전 우성 | 이론식만 참고해 자체 재계산 | [OpenStax biology-2e](https://openstax.org/books/biology-2e/pages/12-2-characteristics-and-traits) |
| X 염색체 연관 열성 유전 | 이론식만 참고해 자체 재계산 | [OpenStax biology-2e](https://openstax.org/books/biology-2e/pages/12-2-characteristics-and-traits) |
| 가계도로 열성 형질 추론 | 이론식만 참고해 자체 재계산 | [OpenStax biology-2e](https://openstax.org/books/biology-2e/pages/12-3-laws-of-inheritance) |
| 유전적 부동의 세대별 분산 | 이론식만 참고해 자체 재계산 | [OpenStax biology-2e](https://openstax.org/books/biology-2e/pages/19-1-population-evolution) |
| DNA 반보존 복제의 밀도 띠 | 이론식만 참고해 자체 재계산 | [OpenStax biology-2e](https://openstax.org/books/biology-2e/pages/14-3-basics-of-dna-replication) |
| 생태계 순일차생산량 | 이론식만 참고해 자체 재계산 | [OpenStax biology-2e](https://openstax.org/books/biology-2e/pages/46-2-energy-flow-through-ecosystems) |
| 종간 경쟁과 개체군 성장 | 이론식만 참고해 자체 재계산 | [OpenStax biology-2e](https://openstax.org/books/biology-2e/pages/45-6-community-ecology) |
| 먹이망 두 갈래의 에너지 흐름 | 이론식만 참고해 자체 재계산 | [OpenStax biology-2e](https://openstax.org/books/biology-2e/pages/46-2-energy-flow-through-ecosystems) |
| 폐쇄 생태계의 영양염 순환 | 이론식만 참고해 자체 재계산 | [OpenStax biology-2e](https://openstax.org/books/biology-2e/pages/46-3-biogeochemical-cycles) |
| 냉각에 따른 결정화 | 이론식만 참고해 자체 재계산 | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e/pages/11-3-solubility) |
| 온도별 용해도 곡선 | 이론식만 참고해 자체 재계산 | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e/pages/11-3-solubility) |
| 이성분계의 증류 분리 | 이론식만 참고해 자체 재계산 | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e/pages/11-4-colligative-properties) |
| 결합각과 분자 극성 | 이론식만 참고해 자체 재계산 | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e/pages/7-6-molecular-structure-and-polarity) |
| 인장 항복과 잔류 변형 | 이론식만 참고해 자체 재계산 | [OpenStax university-physics-volume-1](https://openstax.org/books/university-physics-volume-1/pages/12-4-elasticity-and-plasticity) |
| 배음이 파형에 만드는 음색 차이 | 이론식만 참고해 자체 재계산 | [OpenStax university-physics-volume-1](https://openstax.org/books/university-physics-volume-1/pages/17-4-normal-modes-of-a-standing-sound-wave) |
| 유한 수심 수면파의 분산 | 이론식만 참고해 자체 재계산 | [MIT OCW, The Physics of Waves](https://ocw.mit.edu/courses/8-03sc-physics-iii-vibrations-and-waves-fall-2016/ef731c1b91d77a6db003f6c27e300d25_MIT8_03SCF16_Textbook.pdf) |
| 외계 행성의 별 시선속도 곡선 | 이론식만 참고해 자체 재계산 | [OpenStax astronomy-2e](https://openstax.org/books/astronomy-2e/pages/21-4-planets-beyond-the-solar-system-search-and-discovery) |
| 식쌍성의 중심 통과 광도곡선 | 이론식만 참고해 자체 재계산 | [OpenStax astronomy-2e](https://openstax.org/books/astronomy-2e/pages/18-2-measuring-stellar-masses) |
| 헤스 법칙과 반응 경로 | 이론식만 참고해 자체 재계산 | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e/pages/5-3-enthalpy) |
| 가역 반응의 동적 평형 | 이론식만 참고해 자체 재계산 | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e/pages/13-1-chemical-equilibria) |
| A 추가에 따른 평형 이동 | 이론식만 참고해 자체 재계산 | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e/pages/13-3-shifting-equilibria-le-chateliers-principle) |
| 저항의 줄 열 | 이론식만 참고해 자체 재계산 | [OpenStax university-physics-volume-2](https://openstax.org/books/university-physics-volume-2/pages/9-5-electrical-energy-and-power) |
| 평판의 정상 온도장과 열전도 | 이론식만 참고해 자체 재계산 | [OpenStax university-physics-volume-2](https://openstax.org/books/university-physics-volume-2/pages/1-6-mechanisms-of-heat-transfer) |

| 엔진 | 검증 기준 | 기준표·테스트 수 |
| --- | --- | --- |
| Inheritance·EcosystemFlux·MaterialResponse·WaveObservation·EnergyBalance | 기준 입력 81개, 계측값 195개(실제 최대 상대 오차 4.52 × 10⁻¹⁰, 영점은 정확한 0) | [cases.json](Docs/Prep/stage9d/reference_cases/cases.json) · [Stage9DTests](Assets/OmniLab/Tests/EditMode/Stage9DTests.cs) 107개 |
| 음색 비교 청취 | 기본음만 ↔ 배음 섞음 합성 소리의 220·440 Hz 성분비 = 배음 상대 진폭(2 % 이내) | [Stage9DListenTests](Assets/OmniLab/Tests/EditMode/Stage9DListenTests.cs) |
| 9-D 실험 26개 | 검증·결정성·스냅샷·가이드 checkpoint | [EngineDraftExperimentsTests](Assets/OmniLab/Tests/EditMode/EngineDraftExperimentsTests.cs) |

## 지구 환경·천체·광선·힘·전자기 계면·원자 핵 모형(9-E)

기준값은 아래 공개 자료의 원리·식을 모형 가정 아래 다시 계산한 값이다(Docs/Prep/stage9e/reference_cases/cases.json, 식·전제는 Sources.md). 원문 텍스트·그림·데이터 사본은 넣지 않았다. 해수면은 열팽창 성분만, 별의 연속 스펙트럼은 흑체 정점만 계산하는 등 좁은 수업 모형이며, 데이터가 필요한 항목의 입력은 교육용 가상 계측 범위다(실제 관측값으로 읽지 않는다). 확인일 2026-12-01.

| 현상 | 적용 | 출처 |
| --- | --- | --- |
| 수소 원자 흡수선 | 이론식만 참고해 자체 재계산 | [OpenStax university-physics-volume-3](https://openstax.org/books/university-physics-volume-3/pages/6-4-bohrs-model-of-the-hydrogen-atom) |
| 핵 결합에너지 | 이론식만 참고해 자체 재계산 | [OpenStax university-physics-volume-3](https://openstax.org/books/university-physics-volume-3/pages/10-2-nuclear-binding-energy) |
| 우주배경복사 온도 변화 | 이론식만 참고해 자체 재계산 | [NASA](https://lambda.gsfc.nasa.gov/product/cobe/firas_monopole_spect.html) |
| 빛의 가산 혼합 | 이론식만 참고해 자체 재계산 | [www.w3.org](https://www.w3.org/TR/2025/REC-WCAG21-20250506/relative-luminance.html) |
| 허블 팽창 | 이론식만 참고해 자체 재계산 | [OpenStax university-physics-volume-3](https://openstax.org/books/university-physics-volume-3/pages/11-6-the-big-bang) |
| 밀도에 따른 층 분화 | 이론식만 참고해 자체 재계산 | [NOAA](https://oceanservice.noaa.gov/facts/upwelling.html) |
| 확산 제한 전류 | 이론식만 참고해 자체 재계산 | [OpenStax university-physics-volume-2](https://openstax.org/books/university-physics-volume-2/pages/16-summary) |
| 다이오드 반파 정류 | 이론식만 참고해 자체 재계산 | [OpenStax university-physics-volume-2](https://openstax.org/books/university-physics-volume-2/pages/16-summary) |
| 전기 이중층 충전 | 이론식만 참고해 자체 재계산 | [OpenStax university-physics-volume-2](https://openstax.org/books/university-physics-volume-2/pages/16-summary) |
| 맴돌이 전류 제동 | 이론식만 참고해 자체 재계산 | [OpenStax university-physics-volume-1](https://openstax.org/books/university-physics-volume-1/pages/7-3-work-energy-theorem) |
| 진공 전자기파 | 이론식만 참고해 자체 재계산 | [OpenStax university-physics-volume-2](https://openstax.org/books/university-physics-volume-2/pages/16-summary) |
| 광섬유 입사 수용각 | 이론식만 참고해 자체 재계산 | [OpenStax university-physics-volume-3](https://openstax.org/books/university-physics-volume-3/pages/1-4-total-internal-reflection) |
| 얼음 알베도 되먹임 | 이론식만 참고해 자체 재계산 | [NOAA](https://oceanservice.noaa.gov/facts/upwelling.html) |
| 수소 원자의 이온화 문턱 | 이론식만 참고해 자체 재계산 | [OpenStax university-physics-volume-3](https://openstax.org/books/university-physics-volume-3/pages/6-4-bohrs-model-of-the-hydrogen-atom) |
| 일과 운동 에너지 | 이론식만 참고해 자체 재계산 | [OpenStax university-physics-volume-1](https://openstax.org/books/university-physics-volume-1/pages/7-3-work-energy-theorem) |
| 발광 다이오드 점등 | 이론식만 참고해 자체 재계산 | [OpenStax university-physics-volume-2](https://openstax.org/books/university-physics-volume-2/pages/16-summary) |
| 날개 양력 | 이론식만 참고해 자체 재계산 | [OpenStax university-physics-volume-1](https://openstax.org/books/university-physics-volume-1/pages/7-3-work-energy-theorem) |
| 하층 공기의 신기루 | 이론식만 참고해 자체 재계산 | [OpenStax university-physics-volume-3](https://openstax.org/books/university-physics-volume-3/pages/1-4-total-internal-reflection) |
| 수소 1s 방사 확률 | 이론식만 참고해 자체 재계산 | [OpenStax university-physics-volume-3](https://openstax.org/books/university-physics-volume-3/pages/8-2-the-hydrogen-atom) |
| 전자기 에너지 흐름 | 이론식만 참고해 자체 재계산 | [OpenStax university-physics-volume-2](https://openstax.org/books/university-physics-volume-2/pages/16-summary) |
| 원시별 중력 수축 | 이론식만 참고해 자체 재계산 | [OpenStax astronomy-2e](https://openstax.org/books/astronomy-2e/pages/1-introduction) |
| 방사성 연대 측정 | 이론식만 참고해 자체 재계산 | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e/pages/21-3-radioactive-decay) |
| 물방울의 무지개 분산 | 이론식만 참고해 자체 재계산 | [OpenStax university-physics-volume-3](https://openstax.org/books/university-physics-volume-3/pages/1-4-total-internal-reflection) |
| 적색거성의 반지름과 광도 | 이론식만 참고해 자체 재계산 | [OpenStax astronomy-2e](https://openstax.org/books/astronomy-2e/pages/18-4-the-h-r-diagram) |
| 해수 열팽창과 해수면 | 이론식만 참고해 자체 재계산 | [NOAA](https://oceanservice.noaa.gov/facts/upwelling.html) |
| 계절 일사와 태양 고도 | 이론식만 참고해 자체 재계산 | [NOAA](https://oceanservice.noaa.gov/facts/upwelling.html) |
| 표면파 도달 지연 | 이론식만 참고해 자체 재계산 | [OpenStax university-physics-volume-3](https://openstax.org/books/university-physics-volume-3/pages/1-4-total-internal-reflection) |
| 별 자전의 도플러 선폭 | 이론식만 참고해 자체 재계산 | [OpenStax astronomy-2e](https://openstax.org/books/astronomy-2e/pages/1-introduction) |
| 별의 연속 스펙트럼 | 이론식만 참고해 자체 재계산 | [OpenStax astronomy-2e](https://openstax.org/books/astronomy-2e/pages/5-2-the-electromagnetic-spectrum) |
| 열염 밀도차 | 이론식만 참고해 자체 재계산 | [NOAA](https://oceanservice.noaa.gov/facts/upwelling.html) |
| 얇은 막의 반사 간섭 | 이론식만 참고해 자체 재계산 | [OpenStax university-physics-volume-3](https://openstax.org/books/university-physics-volume-3/pages/3-4-interference-in-thin-films) |
| 에크만 수송과 연안 용승 | 이론식만 참고해 자체 재계산 | [NOAA](https://oceanservice.noaa.gov/facts/upwelling.html) |
| 백색왜성 냉각과 광도 | 이론식만 참고해 자체 재계산 | [OpenStax astronomy-2e](https://openstax.org/books/astronomy-2e/pages/18-4-the-h-r-diagram) |
| 정상 제만 분리 | 이론식만 참고해 자체 재계산 | [OpenStax university-physics-volume-3](https://openstax.org/books/university-physics-volume-3/pages/10-2-nuclear-binding-energy) |

| 엔진 | 검증 기준 | 기준표·테스트 수 |
| --- | --- | --- |
| EarthExchange·StellarSurvey·RayObservation·ForceResponse·FieldReadout·AtomicReadout | 기준 입력 102개, 계측값 111개(실제 최대 상대 오차 약 2.10 × 10⁻⁷, 영점은 정확한 0) | [cases.json](Docs/Prep/stage9e/reference_cases/cases.json) · [Stage9ETests](Assets/OmniLab/Tests/EditMode/Stage9ETests.cs) |
| 9-E 실험 34개 | 검증·결정성·스냅샷·가이드 checkpoint | [EngineDraftExperimentsTests](Assets/OmniLab/Tests/EditMode/EngineDraftExperimentsTests.cs) |

현상 지도 확장 후보 310개(Docs/Prep/stage9e/Map_Expansion.md)는 법칙·필요 데이터·난이도만 적은 목록이다. 아직 계산·데이터를 쓰지 않으므로 출처 행이 없다(구현할 때 현상별로 추가).

## 기본 지도 73개·일상·공학 11개 계측 모형(9-F)

기준값은 아래 공개 자료의 원리·식을 모형 가정 아래 다시 계산한 값이다(Docs/Prep/stage9f/reference_cases/basic.json·expansion.json, 전제는 각 실험 JSON 설명). 원문 텍스트·그림·데이터 사본은 넣지 않았다. 부분 지원 37개는 필요한 관측량 중 일부만 계산하는 좁은 수업 모형이고(예: 대기 열수지는 얼음 면적에 따른 흡수 에너지만, 면적 변화 피드백은 생략), 데이터가 필요한 항목의 입력은 교육용 가상 계측 범위다(실제 관측값으로 읽지 않는다). 확인일 2026-12-01.

| 현상 | 적용 | 출처 |
| --- | --- | --- |
| 별의 핵융합 에너지 | 이론식만 참고해 자체 재계산 | [NASA](https://science.nasa.gov/universe/stars/) |
| 원시별 수축 | 이론식만 참고해 자체 재계산 | [NASA](https://science.nasa.gov/universe/stars/) |
| 적색거성 팽창 | 이론식만 참고해 자체 재계산 | [NASA](https://science.nasa.gov/universe/stars/) |
| 별 스펙트럼 분류 | 이론식만 참고해 자체 재계산 | [NASA](https://science.nasa.gov/universe/stars/) |
| 백색왜성 냉각 | 이론식만 참고해 자체 재계산 | [Oxford University Press(MNRAS)](https://doi.org/10.1093/mnras/112.6.583) |
| 전선과 강수 | 이론식만 참고해 자체 재계산 | [NOAA National Weather Service](https://www.weather.gov/jetstream/fronts) |
| 해들리 순환 | 이론식만 참고해 자체 재계산 | [Met Office](https://www.metoffice.gov.uk/weather/learn-about/weather/atmosphere/global-circulation-patterns) |
| 변성 작용 | 이론식만 참고해 자체 재계산 | [USGS](https://pubs.usgs.gov/gip/collect1/collectgip.html) |
| 탄소 순환 | 이론식만 참고해 자체 재계산 | [NASA](https://science.nasa.gov/climate-change/faq/) |
| 구름 형성 | 이론식만 참고해 자체 재계산 | [NASA](https://science.nasa.gov/climate-change/faq/) |
| 얼음–알베도 되먹임 | 이론식만 참고해 자체 재계산 | [NASA](https://science.nasa.gov/climate-change/faq/) |
| 궤도 요소와 장기 일사 | 이론식만 참고해 자체 재계산 | [NASA](https://science.nasa.gov/earth/climate-change/milankovitch-orbital-cycles-and-their-role-in-earths-climate/) |
| 지형성 강수 | 이론식만 참고해 자체 재계산 | [NASA](https://science.nasa.gov/climate-change/faq/) |
| 해수면 변화 | 이론식만 참고해 자체 재계산 | [NASA](https://science.nasa.gov/climate-change/faq/) |
| 계절별 지표 열수지 | 이론식만 참고해 자체 재계산 | [NASA](https://science.nasa.gov/climate-change/faq/) |
| 연안 용승 | 이론식만 참고해 자체 재계산 | [NASA](https://science.nasa.gov/climate-change/faq/) |
| 세포 내포 | 이론식만 참고해 자체 재계산 | [OpenStax biology-2e](https://openstax.org/books/biology-2e/pages/5-4-bulk-transport) |
| 세포 소기관의 물질 이동 | 이론식만 참고해 자체 재계산 | [OpenStax biology-2e](https://openstax.org/books/biology-2e/pages/4-4-the-endomembrane-system-and-proteins) |
| 생식 격리와 종 분화 | 이론식만 참고해 자체 재계산 | [OpenStax biology-2e](https://openstax.org/books/biology-2e/pages/18-2-formation-of-new-species) |
| 생태 천이 | 이론식만 참고해 자체 재계산 | [OpenStax biology-2e](https://openstax.org/books/biology-2e/pages/45-6-community-ecology) |
| 전자기파 | 이론식만 참고해 자체 재계산 | [OpenStax university-physics-volume-2](https://openstax.org/books/university-physics-volume-2/pages/16-1-maxwells-equations-and-electromagnetic-waves) |
| 강자성체 자화 | 이론식만 참고해 자체 재계산 | [OpenStax university-physics-volume-2](https://openstax.org/books/university-physics-volume-2/pages/12-7-magnetism-in-matter) |
| 줄 열 | 이론식만 참고해 자체 재계산 | [OpenStax university-physics-volume-2](https://openstax.org/books/university-physics-volume-2/pages/9-5-electrical-energy-and-power) |
| 자기 이력 | 이론식만 참고해 자체 재계산 | [OpenStax university-physics-volume-2](https://openstax.org/books/university-physics-volume-2/pages/12-7-magnetism-in-matter) |
| 지구 내부 분화 | 이론식만 참고해 자체 재계산 | [NASA](https://science.nasa.gov/earth/facts/) |
| 해양 산성화 | 이론식만 참고해 자체 재계산 | [NOAA](https://www.noaa.gov/education/resource-collections/ocean-coasts/ocean-acidification) |
| 열염 순환 | 이론식만 참고해 자체 재계산 | [NOAA](https://oceanservice.noaa.gov/education/tutorial_currents/05conveyor1.html) |
| 화학 풍화 | 이론식만 참고해 자체 재계산 | [USGS](https://www.usgs.gov/special-topics/water-science-school/science/erosion-and-weathering) |
| 습윤 부식 | 이론식만 참고해 자체 재계산 | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e/pages/17-6-corrosion) |
| 충전지 삽입 반응 | 이론식만 참고해 자체 재계산 | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e/pages/17-5-batteries-and-fuel-cells) |
| 염다리 전하 균형 | 이론식만 참고해 자체 재계산 | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e/pages/17-2-galvanic-cells) |
| 능동 수송 | 이론식만 참고해 자체 재계산 | [OpenStax biology-2e](https://openstax.org/books/biology-2e/pages/5-3-active-transport) |
| 종 다양성 변화 | 이론식만 참고해 자체 재계산 | [Wiley(Bell System Technical Journal)](https://doi.org/10.1002/j.1538-7305.1948.tb01338.x) |
| 화학 삼투 | 이론식만 참고해 자체 재계산 | [OpenStax biology-2e](https://openstax.org/books/biology-2e/pages/7-4-oxidative-phosphorylation) |
| 경쟁적 효소 저해 | 이론식만 참고해 자체 재계산 | [OpenStax biology-2e](https://openstax.org/books/biology-2e/pages/6-5-enzymes) |
| 해당 과정 | 이론식만 참고해 자체 재계산 | [OpenStax biology-2e](https://openstax.org/books/biology-2e/pages/7-2-glycolysis) |
| 화학 시냅스 전달 | 이론식만 참고해 자체 재계산 | [OpenStax biology-2e](https://openstax.org/books/biology-2e/pages/35-2-how-neurons-communicate) |
| 유기 첨가 반응 | 이론식만 참고해 자체 재계산 | [OpenStax organic-chemistry](https://openstax.org/books/organic-chemistry/pages/7-7-preparing-alkenes-a-preview-of-elimination-reactions) |
| 흑연–다이아몬드 상전이 | 이론식만 참고해 자체 재계산 | [AGU(Journal of Geophysical Research)](https://doi.org/10.1029/JB085iB12p06930) |
| 전자 배치 | 이론식만 참고해 자체 재계산 | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e/pages/6-4-electronic-structure-of-atoms-electron-configurations) |
| 수소 결합 | 이론식만 참고해 자체 재계산 | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e/pages/10-1-intermolecular-forces) |
| 구조 이성질 현상 | 이론식만 참고해 자체 재계산 | [OpenStax organic-chemistry](https://openstax.org/books/organic-chemistry/pages/3-2-alkanes-and-alkane-isomers) |
| 금속 결합 | 이론식만 참고해 자체 재계산 | [OpenStax university-physics-volume-3](https://openstax.org/books/university-physics-volume-3/pages/9-4-free-electron-model-of-metals) |
| 원소의 주기적 성질 | 이론식만 참고해 자체 재계산 | [OpenStax chemistry-atoms-first-2e](https://openstax.org/books/chemistry-atoms-first-2e/pages/3-5-periodic-variations-in-element-properties) |
| 동소체 물성 | 이론식만 참고해 자체 재계산 | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e/pages/18-4-structure-and-general-properties-of-the-nonmetals) |
| 거울상 이성질 | 이론식만 참고해 자체 재계산 | [OpenStax organic-chemistry](https://openstax.org/books/organic-chemistry/pages/5-1-enantiomers-and-the-tetrahedral-carbon) |
| 공유 결합 | 이론식만 참고해 자체 재계산 | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e/pages/7-2-covalent-bonding) |
| 이온 결합 | 이론식만 참고해 자체 재계산 | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e/pages/7-1-ionic-bonding) |
| 분자 구조 | 이론식만 참고해 자체 재계산 | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e/pages/7-6-molecular-structure-and-polarity) |
| 용매화 | 이론식만 참고해 자체 재계산 | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e/pages/11-1-the-dissolution-process) |
| 공비 | 이론식만 참고해 자체 재계산 | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e/pages/10-4-phase-diagrams) |
| 임계점 | 이론식만 참고해 자체 재계산 | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e/pages/10-4-phase-diagrams) |
| 기체의 석출 | 이론식만 참고해 자체 재계산 | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e/pages/10-4-phase-diagrams) |
| 공정 응고 | 이론식만 참고해 자체 재계산 | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e/pages/10-4-phase-diagrams) |
| 응고 곡선 | 이론식만 참고해 자체 재계산 | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e/pages/10-4-phase-diagrams) |
| 반도체 온도 의존성 | 이론식만 참고해 자체 재계산 | [OpenStax university-physics-volume-3](https://openstax.org/books/university-physics-volume-3/pages/9-6-semiconductors-and-doping) |
| 과냉각 | 이론식만 참고해 자체 재계산 | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e/pages/10-4-phase-diagrams) |
| 초임계 유체 | 이론식만 참고해 자체 재계산 | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e/pages/10-4-phase-diagrams) |
| 삼중점 | 이론식만 참고해 자체 재계산 | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e/pages/10-4-phase-diagrams) |
| 전극 과전압 | 이론식만 참고해 자체 재계산 | [IUPAC Gold Book](https://goldbook.iupac.org/terms/view/B00747) |
| 전기영동 | 이론식만 참고해 자체 재계산 | [IUPAC Gold Book](https://goldbook.iupac.org/terms/view/E02022) |
| 연료전지 에너지 변환 | 이론식만 참고해 자체 재계산 | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e/pages/17-5-batteries-and-fuel-cells) |
| 부동태화 | 이론식만 참고해 자체 재계산 | [IUPAC Gold Book](https://goldbook.iupac.org/terms/view/P04448) |
| 고분자 사슬 형성 | 이론식만 참고해 자체 재계산 | [IUPAC Gold Book](https://goldbook.iupac.org/terms/view/D01600) |
| 산화환원 적정 | 이론식만 참고해 자체 재계산 | [IUPAC Gold Book](https://goldbook.iupac.org/terms/view/T06387) |
| 희생 양극 보호 | 이론식만 참고해 자체 재계산 | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e/pages/17-6-corrosion) |
| 휘트스톤 브리지 균형 | 이론식만 참고해 자체 재계산 | [OpenStax university-physics-volume-2](https://openstax.org/books/university-physics-volume-2/pages/10-4-electrical-measuring-instruments) |
| 교차 편광판 사이 중간 편광판 | 이론식만 참고해 자체 재계산 | [OpenStax university-physics-volume-3](https://openstax.org/books/university-physics-volume-3/pages/1-7-polarization) |
| RC 저역 필터 이득 | 이론식만 참고해 자체 재계산 | [OpenStax university-physics-volume-2](https://openstax.org/books/university-physics-volume-2/pages/15-3-rlc-series-circuits-with-ac) |
| 변형 게이지 미세 전압 | 이론식만 참고해 자체 재계산 | [OpenStax university-physics-volume-2](https://openstax.org/books/university-physics-volume-2/pages/10-4-electrical-measuring-instruments) |
| 우주배경복사 | 이론식만 참고해 자체 재계산 | [NASA](https://science.nasa.gov/mission/cobe/) |
| 형광 | 이론식만 참고해 자체 재계산 | [IUPAC Gold Book](https://goldbook.iupac.org/terms/view/S06031) |
| 방사성 추적자의 분포 | 이론식만 참고해 자체 재계산 | [U.S. DOE OSTI](https://www.osti.gov/biblio/4388130) |
| 책장 선반의 중앙 처짐 | 이론식만 참고해 자체 재계산 | [NCEES FE Reference Handbook](https://www.cee.msstate.edu/wp-content/uploads/fe-handbook-10-0-1.pdf#page=144) |
| 자전거 제동 하중 이동 | 이론식만 참고해 자체 재계산 | [Springer](https://doi.org/10.1007/978-3-030-70712-4) |
| 플라이휠 에너지 저장 | 이론식만 참고해 자체 재계산 | [OpenStax university-physics-volume-1](https://openstax.org/books/university-physics-volume-1/pages/10-4-moment-of-inertia-and-rotational-kinetic-energy) |
| 기어열 속도비 | 이론식만 참고해 자체 재계산 | [KHK Gears](https://www.khkgears.co.jp/gear_technology/) |
| 방열판 핀 효율 | 이론식만 참고해 자체 재계산 | [MIT](https://web.mit.edu/16.unified/www/FALL/thermodynamics/notes/node128.html) |
| 병목 공명 주파수 | 이론식만 참고해 자체 재계산 | [UNSW Physics](https://www.phys.unsw.edu.au/jw/Helmholtz.html) |
| 층류 관의 입구 발달 길이 | 이론식만 참고해 자체 재계산 | [ASME](https://doi.org/10.1115/1.2063088) |
| 틈 회절 | 이론식만 참고해 자체 재계산 | [OpenStax university-physics-volume-3](https://openstax.org/books/university-physics-volume-3/pages/4-1-single-slit-diffraction) |
| 두 점원 간섭 | 이론식만 참고해 자체 재계산 | [OpenStax university-physics-volume-1](https://openstax.org/books/university-physics-volume-1/pages/16-5-interference-of-waves) |
| 수면파 굴절 | 이론식만 참고해 자체 재계산 | [OpenStax university-physics-volume-1](https://openstax.org/books/university-physics-volume-1/pages/16-5-interference-of-waves) |
| 지표면파 | 이론식만 참고해 자체 재계산 | [USGS](https://www.usgs.gov/programs/earthquake-hazards/science-earthquakes) |

| 엔진 | 검증 기준 | 기준표·테스트 수 |
| --- | --- | --- |
| Survey 계측 엔진 17종(wave·energy·matter·interface·ecology·atmosphere·phase·reaction·life·climate·stellar·molecule·geo·astro·structures·utility·signals) | 기준 입력 252세트(기본 219·확장 33), 0이 아닌 기대값 대비 최대 상대 오차 약 3.86 × 10⁻⁶ | [basic.json](Docs/Prep/stage9f/reference_cases/basic.json) · [expansion.json](Docs/Prep/stage9f/reference_cases/expansion.json) · [Stage9FTests](Assets/OmniLab/Tests/EditMode/Stage9FTests.cs) 336개 |
| 9-F 실험 84개 | 검증·결정성·스냅샷·가이드 checkpoint | [EngineDraftExperimentsTests](Assets/OmniLab/Tests/EditMode/EngineDraftExperimentsTests.cs) |

## 기본 지도 보강 19개·확장 지도 48개 계측 모형(9-G)

9-F에서 부분이던 기본 지도 18개 현상을 보강했다(예: 얼음–알베도는 얼음 면적과 복사 수지의 시간 변화, 구름·지형성 강수·전선은 응결 뒤 물 분배, 풍화는 면적과 질량의 시간 변화). ENSO는 가상 수온–열약층 결합 진동자(정규화 시간)로 부분 계측만 더했다. 확장 지도는 구조·기계 10, 유체·여과 9, 열·에너지 7, 음향 6, 광학 4, 회로 12개다. 기준값은 아래 공개 자료의 원리·식을 모형 가정 아래 다시 계산한 값이다(Docs/Prep/stage9g/reference_cases, 전제는 Docs/Prep/stage9g/coverage_*.json의 scope와 각 실험 JSON 설명). 원문 텍스트·그림·데이터 사본은 넣지 않았다. 입력 일부는 교육용 가상 계측 범위다. 확장 48개는 실험 초안이 내부 후보 목록만 가리켜 외부 원리 출처가 비어 있다 — Codex 후속 과제로 출처를 채운다. 확인일 2026-12-02.

| 현상 | 적용 | 출처 |
| --- | --- | --- |
| 디지털 음원의 앨리어싱 | 표준 교과·공학 식으로 자체 계산 — 실험 초안에 외부 출처 없음(확인 필요) | [후보 목록](Docs/Prep/stage9e/Map_Expansion.md) |
| 카디오이드 마이크 지향성 | 표준 교과·공학 식으로 자체 계산 — 실험 초안에 외부 출처 없음(확인 필요) | [후보 목록](Docs/Prep/stage9e/Map_Expansion.md) |
| 열린 관의 끝 보정 | 표준 교과·공학 식으로 자체 계산 — 실험 초안에 외부 출처 없음(확인 필요) | [후보 목록](Docs/Prep/stage9e/Map_Expansion.md) |
| 1/4파장 흡음관 | 표준 교과·공학 식으로 자체 계산 — 실험 초안에 외부 출처 없음(확인 필요) | [후보 목록](Docs/Prep/stage9e/Map_Expansion.md) |
| 직육면체 방의 저음 공진 | 표준 교과·공학 식으로 자체 계산 — 실험 초안에 외부 출처 없음(확인 필요) | [후보 목록](Docs/Prep/stage9e/Map_Expansion.md) |
| 방의 잔향 시간 | 표준 교과·공학 식으로 자체 계산 — 실험 초안에 외부 출처 없음(확인 필요) | [후보 목록](Docs/Prep/stage9e/Map_Expansion.md) |
| 유기 첨가 반응 | 이론식만 참고해 자체 재계산 | [OpenStax organic-chemistry](https://openstax.org/books/organic-chemistry/pages/7-7-preparing-alkenes-a-preview-of-elimination-reactions) |
| 구름 형성 | 이론식만 참고해 자체 재계산 | [NASA](https://science.nasa.gov/climate-change/faq/) |
| 습윤 부식 | 이론식만 참고해 자체 재계산 | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e/pages/17-6-corrosion) |
| 강자성체 자화 | 이론식만 참고해 자체 재계산 | [OpenStax university-physics-volume-2](https://openstax.org/books/university-physics-volume-2/pages/12-7-magnetism-in-matter) |
| 전선과 강수 | 이론식만 참고해 자체 재계산 | [NOAA National Weather Service](https://www.weather.gov/jetstream/fronts) |
| 수소 결합 | 이론식만 참고해 자체 재계산 | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e/pages/10-1-intermolecular-forces) |
| 충전지 삽입 반응 | 이론식만 참고해 자체 재계산 | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e/pages/17-5-batteries-and-fuel-cells) |
| 자기 이력 | 이론식만 참고해 자체 재계산 | [OpenStax university-physics-volume-2](https://openstax.org/books/university-physics-volume-2/pages/12-7-magnetism-in-matter) |
| 세포 소기관의 물질 이동 | 이론식만 참고해 자체 재계산 | [OpenStax biology-2e](https://openstax.org/books/biology-2e/pages/4-4-the-endomembrane-system-and-proteins) |
| 부동태화 | 이론식만 참고해 자체 재계산 | [IUPAC Gold Book](https://goldbook.iupac.org/terms/view/P04448) |
| 원소의 주기적 성질 | 이론식만 참고해 자체 재계산 | [OpenStax chemistry-atoms-first-2e](https://openstax.org/books/chemistry-atoms-first-2e/pages/3-5-periodic-variations-in-element-properties) |
| 지표면파 | 이론식만 참고해 자체 재계산 | [USGS](https://www.usgs.gov/programs/earthquake-hazards/science-earthquakes) |
| 이상 강압 변환기의 듀티 | 표준 교과·공학 식으로 자체 계산 — 실험 초안에 외부 출처 없음(확인 필요) | [후보 목록](Docs/Prep/stage9e/Map_Expansion.md) |
| 커패시터의 손실 | 표준 교과·공학 식으로 자체 계산 — 실험 초안에 외부 출처 없음(확인 필요) | [후보 목록](Docs/Prep/stage9e/Map_Expansion.md) |
| 코일에 저장된 에너지 | 표준 교과·공학 식으로 자체 계산 — 실험 초안에 외부 출처 없음(확인 필요) | [후보 목록](Docs/Prep/stage9e/Map_Expansion.md) |
| 모터 역기전력 | 표준 교과·공학 식으로 자체 계산 — 실험 초안에 외부 출처 없음(확인 필요) | [후보 목록](Docs/Prep/stage9e/Map_Expansion.md) |
| 노턴 전류 분배 | 표준 교과·공학 식으로 자체 계산 — 실험 초안에 외부 출처 없음(확인 필요) | [후보 목록](Docs/Prep/stage9e/Map_Expansion.md) |
| 포토다이오드 광전류 | 표준 교과·공학 식으로 자체 계산 — 실험 초안에 외부 출처 없음(확인 필요) | [후보 목록](Docs/Prep/stage9e/Map_Expansion.md) |
| PWM 밝기 평균 | 표준 교과·공학 식으로 자체 계산 — 실험 초안에 외부 출처 없음(확인 필요) | [후보 목록](Docs/Prep/stage9e/Map_Expansion.md) |
| RC 고역 필터 위상 | 표준 교과·공학 식으로 자체 계산 — 실험 초안에 외부 출처 없음(확인 필요) | [후보 목록](Docs/Prep/stage9e/Map_Expansion.md) |
| 직렬 공진의 대역폭 | 표준 교과·공학 식으로 자체 계산 — 실험 초안에 외부 출처 없음(확인 필요) | [후보 목록](Docs/Prep/stage9e/Map_Expansion.md) |
| 테브난 단자 등가 | 표준 교과·공학 식으로 자체 계산 — 실험 초안에 외부 출처 없음(확인 필요) | [후보 목록](Docs/Prep/stage9e/Map_Expansion.md) |
| 전송선 종단 반사 | 표준 교과·공학 식으로 자체 계산 — 실험 초안에 외부 출처 없음(확인 필요) | [후보 목록](Docs/Prep/stage9e/Map_Expansion.md) |
| 전압 분배기의 계기 부하 | 표준 교과·공학 식으로 자체 계산 — 실험 초안에 외부 출처 없음(확인 필요) | [후보 목록](Docs/Prep/stage9e/Map_Expansion.md) |
| 공유 결합 | 이론식만 참고해 자체 재계산 | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e/pages/7-2-covalent-bonding) |
| 얼음–알베도 되먹임 | 이론식만 참고해 자체 재계산 | [NASA](https://science.nasa.gov/climate-change/faq/) |
| 지형성 강수 | 이론식만 참고해 자체 재계산 | [NASA](https://science.nasa.gov/climate-change/faq/) |
| 용매화 | 이론식만 참고해 자체 재계산 | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e/pages/11-1-the-dissolution-process) |
| 방사성 추적자의 분포 | 이론식만 참고해 자체 재계산 | [U.S. DOE OSTI](https://www.osti.gov/biblio/4388130) |
| 화학 풍화 | 이론식만 참고해 자체 재계산 | [USGS](https://www.usgs.gov/special-topics/water-science-school/science/erosion-and-weathering) |
| 엘니뇨–남방진동 | 가상 선형 충전 진동자로 자체 계산(정규화 시간) — 외부 출처 없음(확인 필요) | [보류 검토](Docs/Prep/stage9f/Deferred.md) |
| 개수로 상류·사류 | 표준 교과·공학 식으로 자체 계산 — 실험 초안에 외부 출처 없음(확인 필요) | [후보 목록](Docs/Prep/stage9e/Map_Expansion.md) |
| 관 엘보 손실 | 표준 교과·공학 식으로 자체 계산 — 실험 초안에 외부 출처 없음(확인 필요) | [후보 목록](Docs/Prep/stage9e/Map_Expansion.md) |
| 종이 속 잉크 침투 | 표준 교과·공학 식으로 자체 계산 — 실험 초안에 외부 출처 없음(확인 필요) | [후보 목록](Docs/Prep/stage9e/Map_Expansion.md) |
| 교반 탱크 유동 영역 | 표준 교과·공학 식으로 자체 계산 — 실험 초안에 외부 출처 없음(확인 필요) | [후보 목록](Docs/Prep/stage9e/Map_Expansion.md) |
| 굽지 않은 관의 압력 손실 | 표준 교과·공학 식으로 자체 계산 — 실험 초안에 외부 출처 없음(확인 필요) | [후보 목록](Docs/Prep/stage9e/Map_Expansion.md) |
| 여과층 압력강하 | 표준 교과·공학 식으로 자체 계산 — 실험 초안에 외부 출처 없음(확인 필요) | [후보 목록](Docs/Prep/stage9e/Map_Expansion.md) |
| 순환 펌프 효율 | 표준 교과·공학 식으로 자체 계산 — 실험 초안에 외부 출처 없음(확인 필요) | [후보 목록](Docs/Prep/stage9e/Map_Expansion.md) |
| 침전조 입자 제거 | 표준 교과·공학 식으로 자체 계산 — 실험 초안에 외부 출처 없음(확인 필요) | [후보 목록](Docs/Prep/stage9e/Map_Expansion.md) |
| 비눗방울 압력차 | 표준 교과·공학 식으로 자체 계산 — 실험 초안에 외부 출처 없음(확인 필요) | [후보 목록](Docs/Prep/stage9e/Map_Expansion.md) |
| 카메라 피사계 심도 | 표준 교과·공학 식으로 자체 계산 — 실험 초안에 외부 출처 없음(확인 필요) | [후보 목록](Docs/Prep/stage9e/Map_Expansion.md) |
| 사진 노출과 조리개 | 표준 교과·공학 식으로 자체 계산 — 실험 초안에 외부 출처 없음(확인 필요) | [후보 목록](Docs/Prep/stage9e/Map_Expansion.md) |
| 물 표면의 브루스터 각 | 표준 교과·공학 식으로 자체 계산 — 실험 초안에 외부 출처 없음(확인 필요) | [후보 목록](Docs/Prep/stage9e/Map_Expansion.md) |
| 현미경 개구수 | 표준 교과·공학 식으로 자체 계산 — 실험 초안에 외부 출처 없음(확인 필요) | [후보 목록](Docs/Prep/stage9e/Map_Expansion.md) |
| 로프 감기와 장력 증폭 | 표준 교과·공학 식으로 자체 계산 — 실험 초안에 외부 출처 없음(확인 필요) | [후보 목록](Docs/Prep/stage9e/Map_Expansion.md) |
| 가는 기둥 좌굴 | 표준 교과·공학 식으로 자체 계산 — 실험 초안에 외부 출처 없음(확인 필요) | [후보 목록](Docs/Prep/stage9e/Map_Expansion.md) |
| 탄성 부품 직렬 변위 | 표준 교과·공학 식으로 자체 계산 — 실험 초안에 외부 출처 없음(확인 필요) | [후보 목록](Docs/Prep/stage9e/Map_Expansion.md) |
| 복합 판의 무게중심 | 표준 교과·공학 식으로 자체 계산 — 실험 초안에 외부 출처 없음(확인 필요) | [후보 목록](Docs/Prep/stage9e/Map_Expansion.md) |
| 막대 진자의 주기 | 표준 교과·공학 식으로 자체 계산 — 실험 초안에 외부 출처 없음(확인 필요) | [후보 목록](Docs/Prep/stage9e/Map_Expansion.md) |
| 힘 센서 충격량 | 표준 교과·공학 식으로 자체 계산 — 실험 초안에 외부 출처 없음(확인 필요) | [후보 목록](Docs/Prep/stage9e/Map_Expansion.md) |
| 나사의 힘 증폭 | 표준 교과·공학 식으로 자체 계산 — 실험 초안에 외부 출처 없음(확인 필요) | [후보 목록](Docs/Prep/stage9e/Map_Expansion.md) |
| 회전축 이동과 관성 | 표준 교과·공학 식으로 자체 계산 — 실험 초안에 외부 출처 없음(확인 필요) | [후보 목록](Docs/Prep/stage9e/Map_Expansion.md) |
| 바퀴의 구름 저항 | 표준 교과·공학 식으로 자체 계산 — 실험 초안에 외부 출처 없음(확인 필요) | [후보 목록](Docs/Prep/stage9e/Map_Expansion.md) |
| 노면 진동 전달률 | 표준 교과·공학 식으로 자체 계산 — 실험 초안에 외부 출처 없음(확인 필요) | [후보 목록](Docs/Prep/stage9e/Map_Expansion.md) |
| 열교환기 대수평균 온도차 | 표준 교과·공학 식으로 자체 계산 — 실험 초안에 외부 출처 없음(확인 필요) | [후보 목록](Docs/Prep/stage9e/Map_Expansion.md) |
| 이상 히트펌프 성능 | 표준 교과·공학 식으로 자체 계산 — 실험 초안에 외부 출처 없음(확인 필요) | [후보 목록](Docs/Prep/stage9e/Map_Expansion.md) |
| 벽체 주기 온도의 침투 깊이 | 표준 교과·공학 식으로 자체 계산 — 실험 초안에 외부 출처 없음(확인 필요) | [후보 목록](Docs/Prep/stage9e/Map_Expansion.md) |
| 실내 온도의 열용량 지연 | 표준 교과·공학 식으로 자체 계산 — 실험 초안에 외부 출처 없음(확인 필요) | [후보 목록](Docs/Prep/stage9e/Map_Expansion.md) |
| 냉장고 문 열림 부하 | 표준 교과·공학 식으로 자체 계산 — 실험 초안에 외부 출처 없음(확인 필요) | [후보 목록](Docs/Prep/stage9e/Map_Expansion.md) |
| 복층 벽 단열 | 표준 교과·공학 식으로 자체 계산 — 실험 초안에 외부 출처 없음(확인 필요) | [후보 목록](Docs/Prep/stage9e/Map_Expansion.md) |
| 창호 열관류율 | 표준 교과·공학 식으로 자체 계산 — 실험 초안에 외부 출처 없음(확인 필요) | [후보 목록](Docs/Prep/stage9e/Map_Expansion.md) |

| 엔진 | 검증 기준 | 기준표·테스트 수 |
| --- | --- | --- |
| Survey G 계측 엔진 9종(basic·climate·deferred·structures·fluids·thermal·acoustics·optics·circuits) | 이론 기준 201건, 수지 검증 6건 | [reference_cases](Docs/Prep/stage9g/reference_cases) · [Stage9GTests](Assets/OmniLab/Tests/EditMode/Stage9GTests.cs) 274개 |
| 9-G 실험 67개 | 검증·결정성·스냅샷·가이드 checkpoint | [EngineDraftExperimentsTests](Assets/OmniLab/Tests/EditMode/EngineDraftExperimentsTests.cs) |

<!-- 9H:BEGIN -->
## 확장 지도 화학·전기화학·생물·지구·천문 100개 계측 모형(9-H, Claude)

확장 지도의 화학·전기화학·생물·지구·천문 미지원 현상을 교육용 해석 모형(survey_h_* 엔진, 현상당 실험 1개)으로 구현했다. 아래 공개 자료의 원리·식만 참고해 자체 계산했고 원문 텍스트·그림·데이터 사본은 넣지 않았다. 입력값은 교육용 대표값(가상 시료·계측)이며 각 실험 JSON 설명에 전제를 적었다. 기준값은 엔진과 따로 Python으로 계산했고(시간 변화는 RK4, 음함수는 이분법, 적분은 심프슨·면적분) 교과서 대표값 앵커를 더했다(Docs/Prep/stage9h/reference_cases). 확인일 2026-12-02.

| 현상 | 적용 | 출처 |
| --- | --- | --- |
| 완충 용액의 소량 산 첨가 응답 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e) |
| 이양성자산의 종 분율 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e) |
| 지시약 산형·염기형 색비 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e) |
| 탄산염의 완충 구간 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e) |
| 이온 세기와 활동도 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e) |
| 분배 추출의 여러 소량 분할 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e) |
| 분리 띠의 이론단수 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e) |
| 두 크로마토그래피 띠 분리도 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e) |
| 분광 측정의 공바탕 보정 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e) |
| 표준물질 첨가 역추정 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e) |
| 혼합 색소의 흡광 스펙트럼 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e) |
| 계면활성제의 임계 미셀 농도 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e) |
| 세척액의 부착 일 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e) |
| 식품 유화액의 크리밍 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e) |
| 고분자 겔 팽윤률 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e) |
| 물의 경도 환산 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e) · [USGS](https://www.usgs.gov/special-topics/water-science-school/science/hardness-water) |
| 활성탄의 단층 흡착 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e) |
| 이온 교환 여과의 돌파점 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e) |
| 결정 크기별 개수와 질량 분율 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e) |
| 이상 혼합에서 화학 퍼텐셜 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e) |
| 액간전위의 이동도 의존성 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e) |
| 희석에 따른 몰전도도 변화 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e) |
| 전도도 센서 셀 상수 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e) |
| 차단 계면의 교류 위상 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e) · [OpenStax university-physics-volume-2](https://openstax.org/books/university-physics-volume-2) |
| 전하 전달 임피던스 반원 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e) · [OpenStax university-physics-volume-2](https://openstax.org/books/university-physics-volume-2) |
| 확산 계면의 주파수 스케일 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e) · [OpenStax university-physics-volume-2](https://openstax.org/books/university-physics-volume-2) |
| 축전지 잔량 적분 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e) |
| 방전 종지전압과 가용 용량 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e) |
| 직렬 셀의 용량 병목 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e) |
| 충방전 왕복 효율 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e) |
| 부하 종료 뒤 전압 회복 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e) |
| 전지 온도의 집중 열모형 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e) |
| 전기변색 투과율과 전하 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e) |
| 기준 전극 드리프트 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e) |
| 이상 pH 전극 감도 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e) |
| 산소 센서의 가상 확산막 전류 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e) |
| 고정 전하막 도넌 전위 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e) |
| 선택성 막의 가역 전압 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e) |
| 전기투석 염 이동 효율 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e) |
| 슈퍼커패시터 사용 가능 에너지 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax chemistry-2e](https://openstax.org/books/chemistry-2e) · [OpenStax university-physics-volume-2](https://openstax.org/books/university-physics-volume-2) |
| 잎 경계층 수증기 전달 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax biology-2e](https://openstax.org/books/biology-2e) |
| 숲의 잎 면적과 광 감쇠 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax biology-2e](https://openstax.org/books/biology-2e) |
| 식물 줄기의 물 퍼텐셜 강하 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax biology-2e](https://openstax.org/books/biology-2e) |
| 발아까지 적산 온도 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax biology-2e](https://openstax.org/books/biology-2e) |
| 가상 꽃가루 침강 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax biology-2e](https://openstax.org/books/biology-2e) |
| 햇빛 속 잎 온도 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax biology-2e](https://openstax.org/books/biology-2e) |
| 수조 조류의 깊이별 빛 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax biology-2e](https://openstax.org/books/biology-2e) |
| 동물 질량과 기초대사 상관 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax biology-2e](https://openstax.org/books/biology-2e) |
| 표지 재포획 개체수 추정 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax biology-2e](https://openstax.org/books/biology-2e) |
| 면적과 종수 관계 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax biology-2e](https://openstax.org/books/biology-2e) |
| 섬 종수의 평형 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax biology-2e](https://openstax.org/books/biology-2e) |
| 서식지 점유 평형 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax biology-2e](https://openstax.org/books/biology-2e) |
| 연령별 생존곡선 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax biology-2e](https://openstax.org/books/biology-2e) |
| 연령 구조의 개체군 성장 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax biology-2e](https://openstax.org/books/biology-2e) |
| 먹이 밀도와 포식 섭취 포화 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax biology-2e](https://openstax.org/books/biology-2e) |
| 뿌리 굴수성의 각도 변화 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax biology-2e](https://openstax.org/books/biology-2e) |
| 기공 응답 시간 지연 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax biology-2e](https://openstax.org/books/biology-2e) |
| 줄기의 굴광 방향 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax biology-2e](https://openstax.org/books/biology-2e) |
| 잎차례의 분기각 패턴 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax biology-2e](https://openstax.org/books/biology-2e) |
| 연못 바닥의 산소 수지 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax biology-2e](https://openstax.org/books/biology-2e) |
| 우물 양수의 수위 저하 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [USGS](https://www.usgs.gov/special-topics/water-science-school) |
| 도시 유역의 첨두 유출 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [USGS](https://www.usgs.gov/special-topics/water-science-school) |
| 토양 침윤 전선 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [USGS](https://www.usgs.gov/special-topics/water-science-school) |
| 비가 그친 뒤 하천 유량 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [USGS](https://www.usgs.gov/special-topics/water-science-school) |
| 연안 지하수 염수 경계 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [USGS](https://www.usgs.gov/special-topics/water-science-school) |
| 저류지 유출 지연 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [USGS](https://www.usgs.gov/special-topics/water-science-school) |
| 하천 부유사 이동량 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [USGS](https://www.usgs.gov/special-topics/water-science-school) |
| 모래 입자 이동 개시 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [USGS](https://www.usgs.gov/special-topics/water-science-school) · [OpenStax university-physics-volume-1](https://openstax.org/books/university-physics-volume-1) |
| 해안 접근 파고 변화 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [NOAA Ocean Service](https://oceanservice.noaa.gov/education/tutorial_tides/) · [OpenStax university-physics-volume-1](https://openstax.org/books/university-physics-volume-1) |
| 분조 합성의 조석곡선 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [NOAA Ocean Service](https://oceanservice.noaa.gov/education/tutorial_tides/) |
| 쇄파대 평균 수면 상승 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [NOAA Ocean Service](https://oceanservice.noaa.gov/education/tutorial_tides/) · [OpenStax university-physics-volume-1](https://openstax.org/books/university-physics-volume-1) |
| 호수 수온약층의 안정 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [USGS](https://www.usgs.gov/special-topics/water-science-school) |
| 바람에 따른 지각 온도 지수 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [NOAA National Weather Service](https://www.weather.gov/safety/cold-wind-chill-chart) |
| 공기층의 온위 비교 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax university-physics-volume-1](https://openstax.org/books/university-physics-volume-1) |
| 도시 표면 열수지 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax university-physics-volume-1](https://openstax.org/books/university-physics-volume-1) |
| 가상 추적자의 실외 희석 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax university-physics-volume-1](https://openstax.org/books/university-physics-volume-1) |
| 빙하 축적과 소모 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [USGS](https://www.usgs.gov/special-topics/water-science-school) |
| 빙하 하중 제거 뒤 융기 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [USGS](https://www.usgs.gov/special-topics/water-science-school) |
| 산 아래 지각 뿌리 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [USGS](https://www.usgs.gov/programs/earthquake-hazards) |
| 굴절파 초기 도달시간 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [USGS](https://www.usgs.gov/programs/earthquake-hazards) |
| 각지름과 실제 크기 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax astronomy-2e](https://openstax.org/books/astronomy-2e) |
| 겉보기 등급과 광량비 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax astronomy-2e](https://openstax.org/books/astronomy-2e) |
| 거리 지수로 거리 추정 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax astronomy-2e](https://openstax.org/books/astronomy-2e) |
| 성간 먼지와 색초과 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax astronomy-2e](https://openstax.org/books/astronomy-2e) |
| 세페이드 변광성 거리 사다리 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax astronomy-2e](https://openstax.org/books/astronomy-2e) |
| 성단의 주계열 이탈점 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax astronomy-2e](https://openstax.org/books/astronomy-2e) |
| 주계열 질량과 광도 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax astronomy-2e](https://openstax.org/books/astronomy-2e) |
| 행성 궤도의 항성 플럭스 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax astronomy-2e](https://openstax.org/books/astronomy-2e) |
| 행성의 단순 복사평형 온도 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax astronomy-2e](https://openstax.org/books/astronomy-2e) |
| 궤도 주기의 정수비 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax astronomy-2e](https://openstax.org/books/astronomy-2e) |
| 가장자리 어두워짐과 통과 깊이 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax astronomy-2e](https://openstax.org/books/astronomy-2e) |
| 중심 통과의 유지 시간 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax astronomy-2e](https://openstax.org/books/astronomy-2e) |
| 위성의 조석 변형 한계 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax astronomy-2e](https://openstax.org/books/astronomy-2e) |
| 행성의 중력 영향권 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax astronomy-2e](https://openstax.org/books/astronomy-2e) |
| 항성의 위치 흔들림 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax astronomy-2e](https://openstax.org/books/astronomy-2e) |
| 행성의 위상 광도 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax astronomy-2e](https://openstax.org/books/astronomy-2e) |
| 망원경 집광력의 면적비 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax astronomy-2e](https://openstax.org/books/astronomy-2e) |
| 천체 관측의 배경 잡음 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax astronomy-2e](https://openstax.org/books/astronomy-2e) |
| 고도에 따른 대기 소광 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax astronomy-2e](https://openstax.org/books/astronomy-2e) |
| 유성 복사점 원근 패턴 | 이론식만 참고해 자체 재계산(기준값 별도 계산·앵커) | [OpenStax astronomy-2e](https://openstax.org/books/astronomy-2e) |

| 엔진 | 검증 기준 | 기준표·테스트 수 |
| --- | --- | --- |
| survey_h_chem(화학) | Python 별도 계산 46건 + 교과서 앵커 18건 | [reference_cases/chem.json](Docs/Prep/stage9h/reference_cases/chem.json) · [Stage9HTests](Assets/OmniLab/Tests/EditMode/Stage9HTests.cs) |
| survey_h_echem(전기화학) | Python 별도 계산 48건 + 교과서 앵커 21건 | [reference_cases/echem.json](Docs/Prep/stage9h/reference_cases/echem.json) · [Stage9HTests](Assets/OmniLab/Tests/EditMode/Stage9HTests.cs) |
| survey_h_bio(생물) | Python 별도 계산 56건 + 교과서 앵커 21건 | [reference_cases/bio.json](Docs/Prep/stage9h/reference_cases/bio.json) · [Stage9HTests](Assets/OmniLab/Tests/EditMode/Stage9HTests.cs) |
| survey_h_earth(지구) | Python 별도 계산 54건 + 교과서 앵커 18건 | [reference_cases/earth.json](Docs/Prep/stage9h/reference_cases/earth.json) · [Stage9HTests](Assets/OmniLab/Tests/EditMode/Stage9HTests.cs) |
| survey_h_astro(천문) | Python 별도 계산 42건 + 교과서 앵커 22건 | [reference_cases/astro.json](Docs/Prep/stage9h/reference_cases/astro.json) · [Stage9HTests](Assets/OmniLab/Tests/EditMode/Stage9HTests.cs) |
| 9-H 실험 100개 | 검증·결정성·스냅샷·가이드 checkpoint | [EngineDraftExperimentsTests](Assets/OmniLab/Tests/EditMode/EngineDraftExperimentsTests.cs) |
<!-- 9H:END -->
