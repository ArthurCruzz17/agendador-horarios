# Agendador de Horarios (API REST)

API REST para gestao de agendamentos com Java 21 e Spring Boot, incluindo validacao de conflito de horarios.

## Stack

Java 21, Spring Boot (Web MVC + Data JPA), Hibernate, H2 e Maven Wrapper.

## Executar

```bash
./mvnw spring-boot:run
```

Windows:

```powershell
.\mvnw.cmd spring-boot:run
```

- API: `http://localhost:8080`
- H2 Console: `http://localhost:8080/h2-console`

## Endpoints

Base URL: `http://localhost:8080/agendamentos`

- `POST /agendamentos`
- `GET /agendamentos?data=2026-04-10`
- `PUT /agendamentos?cliente=Arthur%20Cruz&dataHoraAgendamento=2026-04-10T14:00:00`
- `DELETE /agendamentos?cliente=Arthur%20Cruz&dataHoraAgendamento=2026-04-10T14:00:00`

Exemplo de body:

```json
{
  "servico": "Corte",
  "profissional": "Joao",
  "dataHoraAgendamento": "2026-04-10T14:00:00",
  "cliente": "Arthur Cruz",
  "telefone": "11999999999"
}
```

## Regra de conflito (atual)

No estado atual, a validacao considera `servico` e janela de 1 minuto.


