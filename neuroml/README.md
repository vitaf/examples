# NeuroML Examples

Скачано 2026-05-29 из OpenSourceBrain и официального репозитория NeuroML2.

## Источники

| Источник | URL |
|----------|-----|
| NeuroML2 Official Examples | https://github.com/NeuroML/NeuroML2/tree/master/examples |
| BlueBrainProjectShowcase (OSB) | https://github.com/OpenSourceBrain/BlueBrainProjectShowcase/tree/master/NMC/NeuroML2 |
| NetPyNEShowcase (OSB) | https://github.com/OpenSourceBrain/NetPyNEShowcase/tree/master/NeuroML2 |

## Структура

```
examples/neuroml/
├── README.md
├── neurons/          — отдельные нейроны (.cell.nml)
├── networks/         — сети (.net.nml)
├── channels/         — ионные каналы, синапсы, концентрация Ca
└── official/         — официальные примеры NeuroML2 с github.com/NeuroML/NeuroML2
```

---

## Нейроны (`neurons/`) — 10 шт

| Файл | Описание | Размер | Источник |
|------|----------|--------|----------|
| `bAC217_L4_MC_5fa0a62bd0_0_0.cell.nml` | Корзинчатая клетка (basket), слой 4, BBP | 1.3 MB | BlueBrainProjectShowcase |
| `cADpyr229_L23_PC_5ecbf9b163_0_0.cell.nml` | Пирамидальная клетка, слои 2/3, BBP | 358 KB | BlueBrainProjectShowcase |
| `bNAC219_L1_DAC_a9ae5cbbf5_0_0.cell.nml` | Корзинчатая клетка, слой 1, BBP | 297 KB | BlueBrainProjectShowcase |
| `Soma_AllNML2.cell.nml` | Сомы разных типов клеток, BBP | 4.4 KB | BlueBrainProjectShowcase |
| `pyr_4_sym.cell.nml` | Пирамидальная клетка, 4 компартмента | 11 KB | NetPyNEShowcase |
| `bask.cell.nml` | Корзинчатая клетка, 4 компартмента | 3.5 KB | NetPyNEShowcase |
| `HH.cell.nml` | Hodgkin-Huxley с каналами | 2 KB | NetPyNEShowcase |
| `hhcell.cell.nml` | Hodgkin-Huxley с каналами (вариант) | 2 KB | NetPyNEShowcase |
| `RS.cell.nml` | Izhikevich Regular Spiking | 0.6 KB | NetPyNEShowcase |
| `Izhi2007b.cell.nml` | Izhikevich 2007b, абстрактная модель | 0.7 KB | NetPyNEShowcase |

## Сети (`networks/`) — 8 шт

| Файл | Описание | Размер | Источник |
|------|----------|--------|----------|
| `M1.net.nml` | Сеть M1 (большая, много популяций) | 777 KB | NetPyNEShowcase |
| `SimpleNet.net.nml` | Масштабируемая сеть с популяциями | 24 KB | NetPyNEShowcase |
| `HybridSmall.net.nml` | Гибридная сеть: HH + Izhikevich клетки | 11 KB | NetPyNEShowcase |
| `HHSmall.net.nml` | Сеть Hodgkin-Huxley (10 клеток) | 6 KB | NetPyNEShowcase |
| `Spikers.net.nml` | Сеть спайковых нейронов | 4.7 KB | NetPyNEShowcase |
| `DendConn.net.nml` | Мультикомпартментная сеть с дендритными связями | 3.3 KB | NetPyNEShowcase |
| `TwoCell.net.nml` | Сеть из 2 клеток: пирамидальная + корзинчатая | 2.5 KB | NetPyNEShowcase |
| `HHCellNetwork.net.nml` | Простейшая HH-сеть | 1 KB | NetPyNEShowcase |

## Каналы и синапсы (`channels/`) — 11 шт

| Файл | Описание | Источник |
|------|----------|----------|
| `Na_pyr.channel.nml` | Натриевый канал (пирамид. клетка) | NetPyNEShowcase |
| `Kdr_pyr.channel.nml` | Калиевый delayed rectifier (пирамид. клетка) | NetPyNEShowcase |
| `Ca_pyr.channel.nml` | Кальциевый канал (пирамид. клетка) | NetPyNEShowcase |
| `Kahp_pyr.channel.nml` | Калиевый AHP канал (пирамид. клетка) | NetPyNEShowcase |
| `LeakConductance_pyr.channel.nml` | Пассивная утечка (пирамид. клетка) | NetPyNEShowcase |
| `naChan.channel.nml` | Na+ канал, упрощённый | NetPyNEShowcase |
| `kChan.channel.nml` | K+ канал, упрощённый | NetPyNEShowcase |
| `passiveChan.channel.nml` | Пассивный канал | NetPyNEShowcase |
| `NMDA.synapse.nml` | NMDA синапс | NetPyNEShowcase |
| `GJ.nml` | Gap Junction (электрический синапс) | NetPyNEShowcase |
| `Ca_conc.nml` | Модель концентрации Ca²⁺ | NetPyNEShowcase |

## Официальные примеры NeuroML2 (`official/`) — 6 шт

| Файл | Описание | Источник |
|------|----------|----------|
| `NML2_SimpleMorphology.nml` | Клетка с простой морфологией и сегментными группами | NeuroML/NeuroML2 |
| `NML2_FullCell.nml` | Полная клетка с биофизикой (каналы, пассивные свойства) | NeuroML/NeuroML2 |
| `NML2_InstanceBasedNetwork.nml` | Сеть с 3D-популяциями, проекциями и соединениями | NeuroML/NeuroML2 |
| `NML2_SimpleIonChannel.nml` | HH Na+ канал | NeuroML/NeuroML2 |
| `NML2_SynapseTypes.nml` | Alpha, expTwo, блокирующие, пластические, двойные синапсы | NeuroML/NeuroML2 |
| `NML2_AbstractCells.nml` | Абстрактные модели: Izhikevich, AdEx, FitzHugh-Nagumo | NeuroML/NeuroML2 |

---

## Команды загрузки

```bash
# Официальные примеры NeuroML2
curl -sOL "https://raw.githubusercontent.com/NeuroML/NeuroML2/master/examples/NML2_SimpleMorphology.nml"
curl -sOL "https://raw.githubusercontent.com/NeuroML/NeuroML2/master/examples/NML2_FullCell.nml"
curl -sOL "https://raw.githubusercontent.com/NeuroML/NeuroML2/master/examples/NML2_InstanceBasedNetwork.nml"
curl -sOL "https://raw.githubusercontent.com/NeuroML/NeuroML2/master/examples/NML2_SimpleIonChannel.nml"
curl -sOL "https://raw.githubusercontent.com/NeuroML/NeuroML2/master/examples/NML2_SynapseTypes.nml"
curl -sOL "https://raw.githubusercontent.com/NeuroML/NeuroML2/master/examples/NML2_AbstractCells.nml"

# Нейроны Blue Brain Project (OpenSourceBrain)
curl -sOL "https://raw.githubusercontent.com/OpenSourceBrain/BlueBrainProjectShowcase/master/NMC/NeuroML2/Soma_AllNML2.cell.nml"
curl -sOL "https://raw.githubusercontent.com/OpenSourceBrain/BlueBrainProjectShowcase/master/NMC/NeuroML2/bAC217_L4_MC_5fa0a62bd0_0_0.cell.nml"
curl -sOL "https://raw.githubusercontent.com/OpenSourceBrain/BlueBrainProjectShowcase/master/NMC/NeuroML2/bNAC219_L1_DAC_a9ae5cbbf5_0_0.cell.nml"
curl -sOL "https://raw.githubusercontent.com/OpenSourceBrain/BlueBrainProjectShowcase/master/NMC/NeuroML2/cADpyr229_L23_PC_5ecbf9b163_0_0.cell.nml"

# Нейроны, сети и каналы NetPyNEShowcase (OpenSourceBrain)
BASE="https://raw.githubusercontent.com/OpenSourceBrain/NetPyNEShowcase/master/NeuroML2"
curl -sOL "$BASE/HH.cell.nml"
curl -sOL "$BASE/RS.cell.nml"
curl -sOL "$BASE/Izhi2007b.cell.nml"
curl -sOL "$BASE/hhcell.cell.nml"
curl -sOL "$BASE/HHCellNetwork.net.nml"
curl -sOL "$BASE/HHSmall.net.nml"
curl -sOL "$BASE/SimpleNet.net.nml"
curl -sOL "$BASE/Spikers.net.nml"
curl -sOL "$BASE/M1.net.nml"
curl -sOL "$BASE/HybridSmall.net.nml"
curl -sOL "$BASE/naChan.channel.nml"
curl -sOL "$BASE/kChan.channel.nml"
curl -sOL "$BASE/passiveChan.channel.nml"
curl -sOL "$BASE/NMDA.synapse.nml"
curl -sOL "$BASE/GJ.nml"

# Мультикомпартментные модели
curl -sOL "$BASE/multicomp/DendConn.net.nml"

# TwoCells
TWO="https://raw.githubusercontent.com/OpenSourceBrain/NetPyNEShowcase/master/NeuroML2/TwoCells"
curl -sOL "$TWO/TwoCell.net.nml"
curl -sOL "$TWO/pyr_4_sym.cell.nml"
curl -sOL "$TWO/bask.cell.nml"
curl -sOL "$TWO/Na_pyr.channel.nml"
curl -sOL "$TWO/Kdr_pyr.channel.nml"
curl -sOL "$TWO/LeakConductance_pyr.channel.nml"
curl -sOL "$TWO/Ca_pyr.channel.nml"
curl -sOL "$TWO/Kahp_pyr.channel.nml"
curl -sOL "$TWO/Ca_conc.nml"
```
