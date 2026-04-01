# Agendador de Horários (API REST)

Sistema de gestão de agendamentos desenvolvido com **Java 21** e **Spring Boot**. O diferencial do projeto é a implementação de lógica para **prevenção de conflitos de horários**, garantindo que um profissional não tenha dois atendimentos no mesmo slot.

---

## Funcionalidades
- **CRUD Completo:** Cadastro, leitura, atualização e exclusão de agendamentos.
- **Validação de Slots:** Bloqueio automático de horários já preenchidos.
- **Filtro Diário:** Consulta de todos os compromissos por data específica.
- **Persistência Local:** Banco de dados H2 (em memória) para facilitar testes.

## Tecnologias
- **Java 21 (LTS)** & **Spring Boot**
- **Spring Data JPA** & **Hibernate**
- **H2 Database**
- **Lombok** & **Maven**

## Como Executar
1. Clone o repositório.
2. No terminal, execute: `./mvnw spring-boot:run`
3. Acesse o console do banco em: `http://localhost:8080/h2-console`

## 🧪 Testes (Postman)

### Criar Agendamento (POST)
- **Endpoint:** `http://localhost:8080/agendamentos`
- **JSON:**
```json
{
  "servico": "Corte",
  "profissional": "João",
  "dataHoraAgendamento": "2026-04-10T14:00:00",
  "cliente": "Arthur Cruz",
  "telefone": "11999999999"
}
