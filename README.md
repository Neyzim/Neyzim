# Flasney Medeiros

**Desenvolvedor Back-end Java** · Spring Boot, PostgreSQL, Kafka e Docker

Trabalhei mais de 4 anos em telecomunicações, coordenando equipes técnicas, e hoje curso Engenharia de Software. Boa parte dos meus projetos nasceu de problemas dessa área.

[LinkedIn](https://www.linkedin.com/in/flasney-medeiros/) · [Demo do GeoFiber](https://geofiber.netlify.app)

## Projetos

### GeoFiber

[![Mapa do GeoFiber com a lista de clientes que ficam sem sinal se uma caixa parar](https://raw.githubusercontent.com/Neyzim/GeoFiber/main/docs/imagens/impacto.jpg)](https://geofiber.netlify.app)

Documenta redes de fibra óptica em um mapa e mostra quais clientes ficam sem sinal quando um cabo ou uma caixa para.

- Consulta de impacto reduzida de **48 s para cerca de 0,5 s** (de 17.897 para 21 consultas SQL), em uma rede de teste com 2.048 clientes.
- Dados de cada provedor isolados em duas camadas: filtro do Hibernate e Row Level Security do PostgreSQL.
- Mais de 380 testes na API, com PostgreSQL real via Testcontainers.

`Java` `Spring Boot` `PostgreSQL/PostGIS` `Docker` `Angular`

[Back-end](https://github.com/Neyzim/GeoFiber-Backend) · [Front-end](https://github.com/Neyzim/GeoFiber) · [Demo](https://geofiber.netlify.app) (clique em "Experimentar sem cadastro"; o primeiro acesso pode levar 1 a 2 minutos)

### Helios

Monitora a disponibilidade de serviços, gera alertas e publica eventos no Kafka. Um segundo serviço consome esses eventos e abre ordens de serviço automaticamente.

`Java` `Spring Boot` `Kafka` `PostgreSQL` `Prometheus` `Grafana` `Docker`

[Observability](https://github.com/Neyzim/helios-observability) · [Work Order](https://github.com/Neyzim/helios-workOrder)

### Agendador de tarefas

Microsserviços que agendam tarefas e avisam por e-mail. O BFF chama os serviços via OpenFeign e envia os avisos pelo RabbitMQ; o status do envio volta pelo Kafka.

`Java` `Spring Boot` `RabbitMQ` `Kafka` `MongoDB` `PostgreSQL` `JWT`

[BFF](https://github.com/Neyzim/bff-scheduler) · [Usuários](https://github.com/Neyzim/user) · [Tarefas](https://github.com/Neyzim/task-manager) · [Notificações](https://github.com/Neyzim/notification)

### Technician Companion

API que padroniza relatórios de atendimento em campo, com autenticação JWT e controle de acesso por perfil.

`Java` `Spring Boot` `Spring Security` `MySQL` `Docker`

[Repositório](https://github.com/Neyzim/TechnicianCompanion)

## Tecnologias

| | |
|---|---|
| **Back-end** | Java, Spring Boot, Spring Security, Spring Data JPA, Hibernate |
| **Dados** | PostgreSQL, PostGIS, MySQL, MongoDB, Flyway |
| **Mensageria** | Kafka, RabbitMQ |
| **Testes** | JUnit, Mockito, Testcontainers |
| **Ferramentas** | Docker, Git, Swagger/OpenAPI, Prometheus, Grafana |
| **Front-end** | Angular, TypeScript |
