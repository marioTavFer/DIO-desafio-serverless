# Detalhamento do workspace Azure Functions (.NET 8)

## Visão geral
O workspace reúne cinco projetos de Azure Functions personalizados, todos direcionados ao `.NET 8` e configurados com `ImplicitUsings` e `Nullable` habilitados. Cada projeto ilustra um tipo específico de trigger (HTTP, Blob, Timer e Service Bus) e já está preparado com Application Insights via `Program.cs`. Ideal para usos exploratórios, integração com serviços Azure e validação de fluxos de mensagens.

## Objetivo
O objetivo deste workspace é reunir múltiplos exemplos de Azure Functions (.NET 8) para demonstrar integrações típicas com serviços reais: leitura/gravação de blobs (BlobTrigger), inserção via binding SQL (HttpTrigger + SqlOutput), endpoint HTTP simples, agendamento por timer e consumo de mensagens do Service Bus. Todos os hosts compartilham configuração de telemetria (Application Insights) e servem como base para validar fluxos de mensagens, testar conectividade e explorar cenários de integração com Azure Storage, banco SQL e Service Bus.

## Projetos

### `fn_intput_blob`
- **Trigger**: `BlobTrigger` para `samples-workitems/{name}` (connection string `live-dio`).
- **Saída**: `BlobOutput` em `output/{name}-output.txt`.
- **Objetivo**: demonstrar leitura/escrita de blobs com logging em `FunctionContext`.
- **Dependências específicas**: `Azure.Storage.Blobs`, `Azure.Storage.Queues`, `Azure.Storage.Files.Shares`, `Microsoft.Extensions.Azure`.
- **Notas de configuração**: inclua `live-dio` em `local.settings.json` ou segredos do usuário.

### `fn_save_sql`
- **Trigger**: `HttpTrigger` com rota `PostFunction`.
- **Binding de saída**: `SqlOutput` para `dbo.ToDo` via `SqlConnectionString`.
- **Modelo**: `ToDoItem` possui `Id`, `order`, `title`, `url` e `completed`.
- **Comportamento**: gera `Guid`, padroniza `completed` e constrói `url` (atualmente fixo em `google.com/?id=...`).
- **Resposta HTTP**: retorna `201 Created` com o payload.

### `fn_simples`
- **Trigger**: `HttpTrigger` (`GET` e `POST`).
- **Resposta**: `OkObjectResult("Welcome to Azure Functions!")`.
- **Uso**: endpoint de sanity check para testar o ambiente.

### `fn_tempo`

- **Trigger**: `TimerTrigger` com cron `/5 * * * * * *` (a cada 5 segundos).
- **Observações**: loga execução atual e próximo disparo via `TimerInfo.ScheduleStatus`.

### `fn_ler_sb`

- **Trigger**: `ServiceBusTrigger` em `logicapp`.
- **Fluxo**:
  1. Loga ID, conteúdo e Content-Type.
  2. Encaminha payload via `HttpClient` (endpoint configurável).
  3. Em `Success` chama `CompleteMessageAsync`; em falha, `DeferMessageAsync`.
- **Dependências extras**: `Azure.Messaging.ServiceBus`, `Newtonsoft.Json`.
- **Configuração**: preencha a connection string de Service Bus e o endpoint externo.

## Dependências e telemetria

- Todos os projetos usam:
  - `Microsoft.Azure.Functions.Worker` e extensões necessárias (HTTP, Blob, Timer, ServiceBus).
  - `Microsoft.ApplicationInsights.WorkerService` + `Microsoft.Azure.Functions.Worker.ApplicationInsights`.
- `Program.cs` centraliza:

````
services.AddApplicationInsightsTelemetryWorkerService(); services.ConfigureFunctionsApplicationInsights();
````

garantindo que cada host envie métricas ao Application Insights configurado.

## Configuração recomendada
Adicione ao `local.settings.json` (ou variáveis de ambiente):
- `AzureWebJobsStorage` é obrigatório para o runtime.
- `live-dio` alimenta o blob trigger.
- `SqlConnectionString` deve permitir inserções no banco `dbo.ToDo`.
- Ajuste `ServiceBusConnection` e o URL externo em `fn_ler_sb`.
-
````
{ "AzureWebJobsStorage": "<connection-string>", "SqlConnectionString": "<connection-string-sql>", "live-dio": "<connection-string-storage>", "ServiceBusConnection": "<connection-string-servicebus>", "ToDoUri": "<url-opcional>" }
````

## Execução local

1. Restaure/build por projeto:

````
dotnet build fn-intput-blob/fn-intput-blob.csproj
````

2. Inicie com o runtime:
   ```bash
   func start --project fn-intput-blob
   ```
3. Repita para os demais projetos conforme a função que deseja validar.

## Considerações finais
- Separe os secrets nos arquivos de ambiente e nunca os commit.
- Use o Application Insights para monitorar telemetria já habilitada.
- Amplie cada projeto com novos serviços registrando-os em `ConfigureServices` caso necessário.
- Ajuste `ToDoUri` em `fn_save_sql` para refletir um endpoint real se precisar gerar links dinâmicos.

## Nota: Sobre as dependências

O workspace organizado em cinco funções Azure Functions compartilha net8.0 e ImplicitUsings/Nullable habilitados, mas cada projeto descreve suas dependências específicas:

	
**fn_intput_blob**:	Microsoft.Azure.Functions.Worker + extensões HTTP/Blobs; Microsoft.Azure.Functions.Worker.Extensions.Storage.Blobs; Azure.Storage.Blobs/Files.Shares/Queues; Microsoft.Extensions.Azure; Microsoft.Extensions.Configuration.UserSecrets; telemetria App Insights.

**fn_save_sql**:	Microsoft.Azure.Functions.Worker + extensões HTTP; Microsoft.Azure.Functions.Worker.Extensions.Sql (binding de saída); Newtonsoft.Json para desserialização; telemetria App Insights.

**fn_simples**:	Microsoft.Azure.Functions.Worker com extensões HTTP; App Insights (WorkerService + ApplicationInsights).

**fn_tempo**:	Microsoft.Azure.Functions.Worker com extensões HTTP e Timer; App Insights.

**fn_ler_sb**:	Microsoft.Azure.Functions.Worker com extensões HTTP e ServiceBus; Azure.Messaging.ServiceBus; Newtonsoft.Json; App Insights.


**Todos os hosts também referenciam**:  Microsoft.ApplicationInsights.WorkerService, Microsoft.Azure.Functions.Worker.ApplicationInsights e Microsoft.Azure.Functions.Worker.Sdk, além de Microsoft.AspNetCore.App como framework share. Isso garante telemetria unificada e compatibilidade com o runtime do Azure Functions em .NET 8.

## Nota: Sobre Azure Functions, Azure Logic Apps e WebJobs

Embora Azure Functions, Azure Logic Apps e Azure WebJobs sejam serviços distintos dentro do ecossistema Azure, eles compartilham algumas semelhanças e podem ser integrados para criar soluções robustas.

 - Azure Functions é uma plataforma serverless para executar código sob demanda com triggers baseados em eventos, oferecendo suporte completo a linguagens, bindings e escala automática por execução.

 - Azure Logic Apps é um serviço de workflows declarativos: monta integrações visualmente conectando conectores prontos (HTTP, Azure Services, SaaS) e orquestra processos longos com controle de estado, ideal para automações empresariais sem escrever código.

 - WebJobs roda dentro de um App Service (Web App) e executa scripts ou aplicações contínuas ou disparadas por cron/trigger; depende do ciclo de vida do App Service, não escala automaticamente tão bem quanto Functions e exige gerenciamento do host.

**Resumo**: 

 - **Functions =** código leve, disparado por eventos, escala rápida. 

 - **Logic Apps =** integrações visuais e workflows orquestrados. 

 - **WebJobs =** tarefas ligadas ao App Service, mais tradicionais.

 
 **observações**: Projeto da aula do Prof. Henrique Eduardo Souza, ref: https://github.com/hsouzaeduardo/dio-live-function. E, este Readme foi elaborado com ajuda do GPT-5.1-Codex-Mini.