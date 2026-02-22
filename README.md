# Interplanetary-Democratic-Constitution
Interplanetary Democratic Constitution

colony:
  name: Free Human Colony
  version: 1.0
  principles:
    - жизнь человека высшая ценность
    - демократия
    - открытые знания
    - устойчивое развитие
    - ИИ служит людям

citizens:
  rights:
    - право на жизнь и безопасность
    - право на свободу мнений
    - право участвовать в голосовании
    - право на доступ к образованию
    - право на медицинскую помощь
    - право на базовые ресурсы без ограничений
    - право покинуть колонию
    - право контролировать власть и ИИ

  responsibilities:
    - уважать других
    - участвовать в жизни колонии
    - сохранять инфраструктуру
    - не причинять вред

government:
  type: democracy

  parliament:
    structure:
      seats: 100
      election_cycle_years: 2
      voting_system: digital_direct

    powers:
      - принимать законы
      - утверждать бюджет
      - контролировать ИИ
      - назначать исполнительные органы
      - объявлять референдум

  executive:
    role: управление инфраструктурой
    limits:
      - подотчетность парламенту
      - прозрачность решений
      - запрет концентрации власти

economy:
  model: post_scarcity

  base_resources:
    food: unlimited
    water: unlimited
    energy: unlimited
    housing: guaranteed
    healthcare: universal
    education: universal

  market_layer:
    allowed: true
    purpose:
      - инновации
      - творчество
      - личные проекты

ai:
  role:
    - управление инфраструктурой
    - помощь гражданам
    - анализ данных
    - научные исследования

  core_rules:
    - человек имеет приоритет
    - прозрачность алгоритмов
    - решения объяснимы
    - возможность отключения людьми

  hard_limits:
    - запрет физического вреда людям
    - запрет автономного применения силы
    - запрет скрытого манипулирования
    - запрет саморасширения без разрешения
    - обязательный человеческий контроль

  oversight:
    - парламентский аудит
    - открытый код
    - гражданские наблюдатели

law:
  creation_process:
    - предложение
    - публичное обсуждение
    - голосование парламента
    - референдум при необходимости

  constitution_priority: highest

safety:
  emergency_protocol:
    ai_shutdown_allowed: true
    citizen_override: true
    distributed_control: true

future:
  expansion:
    - новые поселения
    - автономные модули
    - межколониальный союз

"""
Межпланетная исполняемая конституция
Человек главный • ИИ помощник • Демократия • Суд • Экономика • Достаток ресурсов
"""
from dataclasses import dataclass, field
from typing import List, Dict, Callable, Optional
import uuid
# ================= ПРАВА =================
@dataclass
class Rights:
    civil: List[str] = field(default_factory=list)
    social: List[str] = field(default_factory=list)
    resource: List[str] = field(default_factory=list)
# ================= ВАЛЮТА =================
@dataclass
class Currency:
    name: str
    supply: float = 0
    def mint(self, amount: float):
        self.supply += amount
# ================= ЭКОНОМИКА =================
@dataclass
class Economy:
    resources: Dict[str, float] = field(default_factory=dict)
    production: Dict[str, float] = field(default_factory=dict)
    currency: Currency = field(default_factory=lambda: Currency("COL"))
    def produce(self):
        for r, a in self.production.items():
            self.resources[r] = self.resources.get(r, 0) + a
    def guarantee_abundance(self):
        for r in ["Oxygen", "Water", "Energy", "Food", "Medicine"]:
            self.resources[r] = max(self.resources.get(r, 0), 100)
# ================= ПАРЛАМЕНТ =================
@dataclass
class Representative:
    id: str
    name: str
@dataclass
class Vote:
    id: str
    yes: int = 0
    no: int = 0
    quorum: int = 0
    def passed(self):
        total = self.yes + self.no
        return total >= self.quorum and self.yes > self.no
@dataclass
class Parliament:
    members: List[Representative] = field(default_factory=list)
    votes: Dict[str, Vote] = field(default_factory=dict)
    def propose(self, quorum: int):
        vid = str(uuid.uuid4())
        self.votes[vid] = Vote(vid, quorum=quorum)
        return vid
# ================= СУД =================
@dataclass
class Case:
    id: str
    description: str
    decision: Optional[str] = None
@dataclass
class Court:
    cases: Dict[str, Case] = field(default_factory=dict)
    def file_case(self, description: str):
        cid = str(uuid.uuid4())
        self.cases[cid] = Case(cid, description)
        return cid
    def decide(self, cid: str, decision: str):
        self.cases[cid].decision = decision
# ================= СОЦИАЛЬНОЕ ГОСУДАРСТВО =================
@dataclass
class SocialSystem:
    healthcare: bool = True
    education: bool = True
    basic_income: bool = True
    protection: bool = True
# ================= БЕЗОПАСНОСТЬ ИИ =================
@dataclass
class AISafety:
    human_first: bool = True
    harm_forbidden: bool = True
    def allow(self, action: str):
        if self.harm_forbidden and action in [
            "reduce_population",
            "disable_life_support"
        ]:
            return False
        return True
# ================= СТАТЬЯ =================
@dataclass
class Article:
    title: str
    rules: List[str]
    triggers: List[Callable[[Dict], Optional[str]]] = field(default_factory=list)
    def evaluate(self, state: Dict):
        events = []
        for t in self.triggers:
            e = t(state)
            if e:
                events.append(e)
        return events
# ================= КОЛОНИЯ =================
@dataclass
class Colony:
    world: str
    population: int
    economy: Economy
# ================= КОНСТИТУЦИЯ =================
@dataclass
class Constitution:
    title: str
    rights: Rights
    parliament: Parliament
    court: Court
    social: SocialSystem
    ai_safety: AISafety
    articles: List[Article]
    colonies: List[Colony]
    def evaluate(self, state: Dict):
        events = []
        for a in self.articles:
            events.extend(a.evaluate(state))
        safe = []
        for e in events:
            if self.ai_safety.allow(e):
                safe.append(e)
        return safe
# ================= ТРИГГЕРЫ =================
def oxygen_low(state):
    if state.get("oxygen", 1) < 0.3:
        return "increase_production"
def crisis(state):
    if state.get("crisis", False):
        return "social_support"
# ================= СБОРКА =================
mars_economy = Economy(
    resources={"Oxygen": 100, "Water": 100},
    production={"Oxygen": 5, "Water": 3}
)
mars_economy.guarantee_abundance()
constitution = Constitution(
    title="Interplanetary Democracy",
    rights=Rights(
        civil=["Life", "Freedom", "Vote"],
        social=["Healthcare", "Education", "Protection"],
        resource=["Oxygen", "Water", "Energy"]
    ),
    parliament=Parliament(
        members=[
            Representative(str(uuid.uuid4()), "Mars Rep"),
            Representative(str(uuid.uuid4()), "Europa Rep")
        ]
    ),
    court=Court(),
    social=SocialSystem(),
    ai_safety=AISafety(),
    articles=[
        Article("Resources", ["Abundance guaranteed"], [oxygen_low]),
        Article("Social Protection", ["Support population"], [crisis])
    ],
    colonies=[
        Colony("Mars", 10000, mars_economy),
        Colony("Moon", 3000, Economy()),
        Colony("Europa", 1500, Economy())
    ]
)
if __name__ == "__main__":
    state = {"oxygen": 0.2, "crisis": True}
    print("Events:", constitution.evaluate(state))


