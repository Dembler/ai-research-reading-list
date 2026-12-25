# AI Research Reading List

Подборка научных работ и открытых инженерных материалов об AI-агентах, тестировании программного обеспечения, качестве веб-интерфейсов и embedded AI.

Здесь собраны ссылки на первоисточники и короткие аннотации. Оценки моделей и экспериментальные результаты отражают условия исследований авторов, а не независимую проверку. Препринты могут меняться. Полные тексты хранятся у авторов и издателей.

## 1. AI-агенты и верификация кода

| Работа | Год | Зачем читать |
|---|---:|---|
| [Patch-Conditioned Regression Recovery from Partial Success in Coding Agents](https://arxiv.org/abs/2612.41320) | 2026 | 67 частично успешных состояний на 43 задачах SWE-bench: как восстановить старое поведение, не отменив целевое исправление. |
| [CPE: Certified Partial Execution for Consensus-Based Program Selection](https://arxiv.org/abs/2612.40978) | 2026 | Сокращение затрат на проверку вариантов программ при определённых условиях эквивалентности полному перебору. |
| [TestSuiteBench](https://arxiv.org/abs/2610.13065) · [код и данные](https://github.com/eth-sri/testsuitebench) | 2026 | Проверка качества сгенерированных наборов тестов через мутации и требования. |
| [TraceDev: A Traceability-Driven Multi-agent Framework for Requirement-to-Code Development](https://arxiv.org/abs/2607.18886) | 2026 | Связь между требованиями, кодом и проверками в многоагентной разработке. |
| [Adaptive Test Selection and Refinement for RL in Program Repair and Unit Test Generation](https://arxiv.org/abs/2612.37932) | 2026 | Адаптивный выбор и уточнение тестов при обучении моделей ремонта и генерации тестов. |
| [ProgRouter](https://arxiv.org/abs/2608.25992) | 2026 | Динамический выбор вычислительных ресурсов по ходу агентной задачи. |
| [Agentic LMs: Hunting Down Test Smells](https://arxiv.org/abs/2504.07277) | 2025 | Сравнение одно- и многоагентных конфигураций на поиске и исправлении проблем тестов. |
| [The Last Line of Code! Reconstituting the Role of Software Engineers in Agentic Coding](https://arxiv.org/abs/2612.41096) | 2026 | Качественное исследование того, как меняется роль инженера при делегировании кода агентам. |

## 2. Frontend, UI/UX и доступность

| Работа | Год | Зачем читать |
|---|---:|---|
| [DesignBench: A Comprehensive Benchmark for MLLM-based Front-end Code Generation](https://arxiv.org/abs/2506.06251) · [код](https://github.com/WebPAI/DesignBench) | 2025 | Сравнение генерации, редактирования и ремонта интерфейсов, включая Vue, React и Angular. |
| [Design Theater: A Benchmark for Generative UI](https://arxiv.org/abs/2607.22928) | 2026 | Измерение расхождения между объяснениями системы о дизайне и фактически реализованным интерфейсом. |
| [A11YN: Aligning LLMs for Accessible Web UI Code Generation](https://arxiv.org/abs/2510.13914) | 2025 | Оценка и улучшение доступности веб-интерфейсов, созданных LLM. |
| [DesignCoder: Hierarchy-Aware and Self-Correcting UI Code Generation with Large Language Models](https://arxiv.org/abs/2506.13663) | 2025 | Иерархия компонентов и визуальная самокоррекция при генерации UI. |
| [WebRenderBench: Enhancing Web Interface Generation through Layout-Style Consistency and Reinforcement Learning](https://arxiv.org/abs/2510.04097) | 2025 | Метрики согласованности расположения и стилей элементов на готовом рендере. |
| [Fault Localization in Web Applications via Model Finding](https://arxiv.org/abs/1608.07883) | 2016 | Формальная локализация причин визуальных дефектов веб-страниц, включая наложения элементов. |

## 3. Arduino, ESP32 и embedded AI

Инженерные примеры и официальные материалы, не научные публикации:

- [Arduino Uno R3 — документация платы](https://docs.arduino.cc/hardware/uno-rev3/) — базовые характеристики и распиновка.
- [ESP-IDF Programming Guide](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/) — официальная документация ESP32.
- [Wokwi: ESP32 Wi-Fi](https://docs.wokwi.com/guides/esp32-wifi) — сетевые возможности симуляции.
- [OpenGlass](https://github.com/BasedHardware/OpenGlass) — пример устройства с камерой, микрофоном и внешней AI-обработкой. Исторический проект: репозиторий больше не поддерживается, актуальная разработка перенесена в Omi. Использовать как референс, а не инструкцию для текущей сборки.

## Порядок чтения

1. PCRR, CPE, TestSuiteBench и TraceDev — оценка надёжности агентных систем.
2. DesignBench, Design Theater и A11YN — проверяемые критерии качества интерфейсов.
3. Официальная документация Arduino и ESP32 — практические основы embedded AI.

Новые материалы добавляются по темам без дублирования, желательно с прямой ссылкой на работу, датой и кратким объяснением её инженерной ценности.
