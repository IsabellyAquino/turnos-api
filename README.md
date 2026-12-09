# 📘 Gestão de Turnos
 
Sistema web para **gerenciar turnos de analistas**, com registro de data, horário, motivo e status, incluindo cadastro, listagem com filtros e paginação.
 
> Projeto de estudo feito em dupla, publicado para praticar desenvolvimento full stack com .NET e Vue.
 

 
---
 
## 🧩 Stack
 
| Camada | Tecnologias |
|---|---|
| Backend | .NET 8, ASP.NET Core Web API, Entity Framework Core, SQLite, Swagger |
| Frontend | Vue 3, Vite, Vue Router, Axios |
 
**Padrão de resposta da API:** todas as respostas usam o envelope `ApiResponse<T>` (`success`, `message`, `errors`, `data`, `pagination`).
 
---
 
## 🗂️ Estrutura do repositório
 
```
turnos-api/
├─ Turnos.Api/                 # Backend (.NET)
│  ├─ Common/                  # ApiResponse e paginação
│  ├─ Controllers/             # TurnosController
│  ├─ Domain/                  # Analista, Projeto, Turno, StatusTurno
│  ├─ DTOs/                    # Contratos de entrada e saída
│  ├─ Infrastructure/          # AppDbContext (EF Core + SQLite)
│  ├─ Services/                # ITurnoService, TurnoService (regras de negócio)
│  └─ Program.cs
│
└─ Frontend/
   └─ turnos-frontend/         # Vue 3 + Vite
      └─ src/
         ├─ services/api.js    # Cliente HTTP (Axios)
         ├─ router/            # Rotas
         └─ views/             # TurnosList.vue, TurnosForm.vue
```
 
---
 
## ✅ Pré-requisitos
 
- [.NET SDK 8](https://dotnet.microsoft.com/download)
- [Node.js](https://nodejs.org/) `^20.19.0` ou `>=22.12.0` e npm
 
---
 
## 🚀 Como rodar
 
### 1. Backend
 
```bash
cd Turnos.Api
dotnet restore
dotnet run
```
 
- A API sobe em `http://localhost:5031`.
- Documentação interativa (Swagger): `http://localhost:5031/swagger`.
- Na primeira execução, o banco SQLite (`turnos.db`) é **criado automaticamente** e populado com analistas e projetos de exemplo (dados fictícios).
 
> Para recriar o banco do zero, pare a API e apague o arquivo `turnos.db`.
 
### 2. Frontend
 
```bash
cd Frontend/turnos-frontend
npm install
cp .env.example .env
npm run dev
```
 
O arquivo `.env` precisa conter:
 
```
VITE_API_BASE_URL=http://localhost:5031
```
 
Acesse: `http://localhost:5173`
 
### CORS
 
A API aceita requisições de `http://localhost:5173` e `http://localhost:5174`. Se o frontend rodar em outra porta, ajuste a política de CORS no `Program.cs`.
 
---
 
## 📡 Endpoints
 
### `GET /turnos` — listar com filtros e paginação
 
| Parâmetro | Tipo | Descrição |
|---|---|---|
| `analistaId` | int | Filtra por analista |
| `projetoId` | int | Filtra por projeto |
| `status` | string | `Concluido`, `Pendente` ou `Cancelado` |
| `dataInicio` | date | Data inicial (`AAAA-MM-DD`) |
| `dataFim` | date | Data final (`AAAA-MM-DD`) |
| `page` | int | Página (padrão: 1) |
| `pageSize` | int | Itens por página (padrão: 20) |
 
Exemplos:
 
```
/turnos
/turnos?analistaId=1&dataInicio=2025-12-01&dataFim=2025-12-31
/turnos?status=Pendente&page=2&pageSize=10
```
 
Resposta:
 
```json
{
  "success": true,
  "message": "Lista de turnos",
  "errors": null,
  "data": [ { "id": 1, "data": "2025-12-08T00:00:00", "horaInicio": "08:00:00", "horaFim": "12:30:00", "duracaoMinutos": 270, "motivo": "Atendimento", "status": "Concluido", "analistaId": 1, "projetoId": 1, "observacoes": null, "ativo": true } ],
  "pagination": { "page": 1, "pageSize": 20, "totalItems": 1, "totalPages": 1 }
}
```
 
### `POST /turnos` — criar turno
 
```json
{
  "data": "2025-12-08T00:00:00",
  "horaInicio": "08:00:00",
  "horaFim": "12:30:00",
  "motivo": "Atendimento e análise",
  "status": "Concluido",
  "analistaId": 1,
  "projetoId": 1,
  "observacoes": "Opcional",
  "ativo": true
}
```
 
**Regras de negócio validadas:**
 
- O analista deve existir e estar ativo.
- O projeto, se informado, deve existir e estar ativo.
- A hora de fim deve ser maior que a hora de início (a duração é calculada em minutos).
- Turno com status `Cancelado` deve ter `ativo = false`.
 
Em caso de falha, a API retorna `400` com a lista de erros em `errors`.
 
---
 
## 🧪 Testando rápido
 
Pelo Swagger (`/swagger`) ou com curl:
 
```bash
curl "http://localhost:5031/turnos?analistaId=1"
```
 
---
 
## 🛠️ Problemas comuns
 
- **Erro de CORS:** confirme que o frontend está em `http://localhost:5173` e que a API está rodando.
- **Frontend não encontra a API:** verifique se o `.env` existe e se `VITE_API_BASE_URL` aponta para a porta da API. Reinicie o `npm run dev` depois de alterar o `.env`.
- **Erro 400 ao criar turno:** leia a lista `errors` na resposta, ela explica qual regra falhou.
- **Banco com dados antigos:** apague o `turnos.db` e rode a API novamente.
 
---
 
## 🗺️ Roadmap
 
- [ ] `GET /turnos/{id}`, `PUT /turnos/{id}` e cancelamento de turno
- [ ] Endpoints de analistas e projetos (para listas suspensas no frontend)
- [ ] Bloquear turnos com horários sobrepostos para o mesmo analista
- [ ] Validação de entrada (`Page`, `PageSize`, `Motivo`)
- [ ] Testes automatizados do `TurnoService` (xUnit)
- [ ] Migrations do EF Core no lugar de `EnsureCreated()`
- [ ] Frontend: listas suspensas, paginação com botões, editar e cancelar turno
- [ ] Docker Compose e GitHub Actions (build e testes)
 
---
 
## 🤝 Como contribuir (fluxo da dupla)
 
1. Crie uma branch a partir da `main`: `git checkout -b feature/nome-da-tarefa`
2. Faça commits pequenos e descritivos (`feat:`, `fix:`, `docs:`, `chore:`).
3. Envie a branch e abra um **Pull Request**.
4. A outra pessoa revisa antes do merge na `main`.
 
---
 
## 👩‍💻 Autoras
 
- [Gabriela Lima](https://github.com/GabizLlima)
- [Isabelly Aquino](https://github.com/IsabellyAquino)
 

 