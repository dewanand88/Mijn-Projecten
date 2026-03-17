# Mijn-Projectengraph TD
    %% Hoofdstructuur
    A[Algemeen Beheer] --> B[IT & Systeembeheer]
    A --> C[Productie & Exploitatie]
    A --> D[Financiële Administratie]

    %% IT Sectie
    subgraph IT_Projecten [Digitale Infrastructuur]
        B --> B1(Serverbeheer & AD)
        B --> B2(Software Ontwikkeling)
        B2 --> B2a[Informatie Portal]
        B2 --> B2b[Kasboek Applicatie]
    end

    %% Productie Sectie
    subgraph Operationeel [Productie & Logistiek]
        C --> C1(Kweekproces)
        C --> C2(Verpakking & Labels)
        C1 --> C1a[Temperatuurbeheer]
    end

    %% Financiën
    subgraph Boekhouding [Financieel Overzicht]
        D --> D1[Kasbeheer]
        D1 --> D1a[Groentenkas]
        D1 --> D1b[Lasserijkas]
    end

    %% Styling voor overzicht (kleuren)
    style A fill:#f9f,stroke:#333,stroke-width:2px
    style B fill:#bbf,stroke:#333
    style C fill:#bfb,stroke:#333
    style D fill:#fdb,stroke:#333
