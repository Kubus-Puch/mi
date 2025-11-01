mermaid

flowchart TD
    %% Стили
    classDef startEnd fill:#e1f5e1,stroke:#4caf50,stroke-width:2px,color:#000;
    classDef auto fill:#e3f2fd,stroke:#2196f3,stroke-width:2px,color:#000;
    classDef manual fill:#fff3e0,stroke:#ff9800,stroke-width:2px,color:#000;
    classDef decision fill:#fce4ec,stroke:#e91e63,stroke-width:2px,color:#000;
    classDef kkk fill:#f3e5f5,stroke:#9c27b0,stroke-width:2px,color:#000;
    classDef end fill:#ffebee,stroke:#f44336,stroke-width:2px,color:#000;

    %% Основной поток
    A([Заявка от клиента\nчерез ДБО / партнёра]):::startEnd
    A --> B{Автоматическая\nвалидация}
    B -->|Не пройдена| C[Авто-отказ\n+ уведомление]:::end
    B -->|Пройдена| D[Сбор данных\n(параллельно)]:::auto

    %% Параллельные проверки
    subgraph Параллельные проверки [ ]
        direction TB
        D1[ФМС\nпаспорт]:::auto
        D2[БКИ\n(ОКБ, НБКИ, Equifax)]:::auto
        D3[ФНС\nвыручка, налоги]:::auto
        D4[СФР\nдоходы]:::auto
        D5[Росреестр\nзалог]:::auto
        D6[Контур.Фокус\nюр.лицо]:::auto
        D7[ФСИН\nрозыск]:::auto
        D8[Другие\n(ГИБДД, РСА, SRG)]:::auto
    end

    D --> D1 & D2 & D3 & D4 & D5 & D6 & D7 & D8
    D1 & D2 & D3 & D4 & D5 & D6 & D7 & D8 --> E[Обогащение профиля\n+ ИИ-нормализация]:::auto

    %% Скоринг
    E --> F[Скоринг\n(ML + Low-code правила)]:::auto
    F --> G{XAI-отчёт\n+ балл}
    G --> H{Скоринговый\nбалл?}

    %% Решение по порогам
    H -->|≥ 680| I[Авто-одобрение\n+ договор]:::auto
    H -->|< 550| J[Авто-отказ\n+ уведомление]:::end
    H -->|550–680\nили конфликт| K[Ручной андеррайтинг\n(задача в CRM)]:::manual

    %% Ручной андеррайтинг
    K --> L{Андеррайтер\nрешение?}
    L -->|Одобрить| I
    L -->|Отказать| J
    L -->|На ККК| M[Направление\nна ККК]:::kkk

    %% ККК
    subgraph ККК [Корпоративный кредитный комитет]
        direction TB
        M1[Формирование материалов\n(XAI, БКИ, ФНС, ...)]:::auto
        M2[Рассылка членам ККК\n(24 ч на ознакомление)]:::auto
        M3[Онлайн-голосование\nили видеозаседание\n(ЭП обязательно)]:::kkk
        M4{Кворум ≥ 70%?}
        M4 -->|Нет| M5[Перенос / отказ]:::end
        M4 -->|Да| M6{>50% ЗА?}
        M6 -->|Да| M7[ОДОБРЕНО\n+ протокол с ЭП]:::auto
        M6 -->|Нет| M8[ОТКАЗАНО\n+ протокол с ЭП]:::end
    end

    M --> M1 --> M2 --> M3 --> M4
    M7 --> I
    M8 --> J

    %% Завершение
    I --> N[Выдача кредита\n+ договор (ЭДО)]:::auto
    N --> O[Уведомление клиента\nи партнёра]:::auto
    J --> O

    %% Мониторинг
    O --> P[Логирование\n+ аудит]:::auto
    P --> Q[Мониторинг\n(дашборд, отчёты)]:::auto

    %% Партнёрский поток (опционально)
    subgraph Партнёр [Партнёрский блок]
        R[Учёт партнёра\nкомиссии, акты]:::auto
        S[Авто-выплата комиссии]:::auto
    end
    A --> R
    O --> S

    %% Стили
    class A,I,N,O,P,Q startEnd
    class D,D1,D2,D3,D4,D5,D6,D7,D8,E,F,G,M1,M2,M7,R,S auto
    class K,L manual
    class B,H,L,M4,M6 decision
    class M,M3 kkk
    class C,J,M5,M8 end