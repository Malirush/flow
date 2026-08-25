# Flow — guia técnico de arquitetura, cadastros, provedores e custos

**Documento para a equipe de desenvolvimento**  
**Pesquisa atualizada em 24 de agosto de 2026**  
**Valores em dólares americanos (USD), antes de impostos, salvo indicação contrária**

> Este documento é uma recomendação técnica e financeira para planejamento. Não substitui aconselhamento jurídico, tributário ou de telecomunicações. Preços de operadoras, regras de lojas e exigências de cadastro mudam; eles devem ser conferidos novamente antes do piloto pago e antes do lançamento público.

## 1. Decisão recomendada em uma página

A forma mais segura de construir o Flow não é colocar um eSIM no telefone do profissional e também não é tentar ler as mensagens antigas do iPhone ou Android. Para o MVP, cada negócio recebe um **número local americano hospedado na nuvem**. O cliente continua enviando SMS ou MMS pelo Apple Messages ou Google Messages. A operadora entrega a mensagem ao provedor do Flow; o profissional lê e responde dentro do nosso aplicativo.

Arquitetura recomendada para o primeiro produto utilizável:

- aplicativo em **Flutter**; React Native também é uma boa escolha se a equipe já domina TypeScript;
- **Supabase/PostgreSQL** para autenticação, dados relacionais, regras por empresa e arquivos;
- um backend em **TypeScript**, executado no Cloud Run, para webhooks, envio de mensagens, tradução, filas e integrações;
- **Twilio**, com uma subconta e um Messaging Service por empresa, no primeiro piloto;
- uma interface interna de provedor desde o primeiro dia, para ser possível trocar uma empresa para **Telnyx** depois sem reescrever o aplicativo;
- **Google Cloud Translation NMT** inicialmente, mantendo AWS Translate como alternativa de menor preço por caractere;
- login por **código SMS**, sessão persistente e biometria local; sem senha e sem e-mail como credencial;
- assinatura cobrada no site pelo **Stripe**; o aplicativo apenas reconhece a assinatura já existente, sujeito às regras vigentes das lojas;
- SMS/MMS no MVP; voz, voicemail, portabilidade de número e RCS entram em fases posteriores.

O ponto mais importante para o negócio: **não vender plano ilimitado**. O custo é por segmento de SMS, não por bolha que aparece na tela. Um emoji ou caractere fora do conjunto GSM-7 pode transformar uma mensagem em dois, três ou mais segmentos e multiplicar o custo.

## 2. O que o Flow será — e o que ele não será

### O fluxo correto

```text
Cliente
  Apple Messages / Google Messages / app SMS comum
                │
                │ SMS ou MMS para o número comercial
                ▼
     Operadora móvel do cliente
                │
                ▼
 Twilio/Telnyx/Bandwidth — número hospedado
                │ webhook assinado
                ▼
 Backend Flow ── fila ── tradução ── banco de dados
                │
                ▼ push
         Aplicativo Flow do profissional
```

O cliente não instala o Flow. Para ele, a conversa parece uma conversa normal com um número comercial americano. Quem instala o Flow é o profissional ou a equipe do negócio.

No iPhone do cliente, essa conversa normalmente aparecerá como **SMS/MMS, a bolha verde**, e não como iMessage azul. No Android, o Google Messages usará SMS/MMS quando o número Flow não estiver habilitado para RCS. Isso não impede o cliente de usar o aplicativo clássico; apenas define qual rede transporta a mensagem.

### Limitações que precisam estar claras para todos

1. **O Flow não pode importar o histórico geral do Apple Messages em iPhones nos Estados Unidos.** A API atual da Apple para um aplicativo ser o mensageiro de operadora padrão é limitada a contas e dispositivos elegíveis na União Europeia; ela não resolve o produto americano. A permissão de aplicativo de mensagens instantâneas também não dá acesso ao banco privado do Apple Messages. Consulte a [TelephonyMessagingKit da Apple](https://developer.apple.com/documentation/TelephonyMessagingKit) e a [documentação de aplicativo de mensagens padrão](https://developer.apple.com/documentation/Messages/Preparing-your-app-to-be-the-default-messaging-app).
2. No Android, ler e enviar SMS do chip exige que o aplicativo seja o **aplicativo SMS padrão**, além de aprovação para permissões restritas no Google Play. Isso seria outro produto, com maior risco de rejeição, e não deve ser dependência do MVP. Consulte as [regras de default handlers do Android](https://developer.android.com/guide/topics/permissions/default-handlers) e a [política de permissões de SMS do Google Play](https://support.google.com/googleplay/android-developer/answer/10208820).
3. O número comercial hospedado não precisa estar instalado como eSIM. Na verdade, para a arquitetura proposta, **não deve estar**. O provedor recebe a mensagem na nuvem e chama nosso webhook.
4. O Flow não obtém automaticamente o nome ou a foto privada do remetente a partir da Apple ou do Google. Com autorização do profissional, o aplicativo pode comparar o número com a agenda local e importar o nome e, quando a plataforma permitir, a foto daquele contato. Essa permissão deve ser opcional.
5. A foto e a bio públicas do profissional são dados do perfil do Flow. Elas podem aparecer numa página pública gerada pelo Flow e em futuros cartões de contato, mas não substituem os perfis do Apple Messages ou Google Messages.

## 3. Onde cada cadastro ficará

“Cadastro” aqui significa quatro coisas diferentes. Misturá-las numa única tabela é um erro de arquitetura.

| Cadastro | Fonte oficial dos dados | O que o Flow armazena |
|---|---|---|
| Login do usuário | Supabase Auth ou outro serviço de identidade | `user_id`, telefone verificado, dispositivos, última autenticação e preferências; nunca a senha porque não haverá senha |
| Perfil visível | PostgreSQL do Flow | nome de exibição, foto, bio, serviços, área atendida, horários e idioma da interface |
| Identidade regulatória para SMS | Twilio Trust Hub/TCR, Telnyx ou Bandwidth | IDs externos, tipo de entidade, estado da análise, datas, erros e versão dos dados enviados; o provedor é a fonte de verdade da aprovação |
| Cobrança | Stripe | `customer_id`, `subscription_id`, plano e estado da assinatura; o Flow não armazena número completo do cartão |

Também existem dois níveis de empresa:

- **A empresa dona do Flow:** conta principal no provedor, perfil ISV, conta Stripe, contas Apple/Google, domínio, políticas e infraestrutura.
- **Cada cliente profissional:** um tenant no Flow e, de preferência, uma subconta isolada no provedor de SMS, com cadastro 10DLC, campanha, número e Messaging Service próprios.

### 3.1 Cadastros que os fundadores do Flow precisam fazer

Antes do lançamento comercial:

1. entidade legal e conta bancária capazes de contratar provedores e receber Stripe;
2. EIN da empresa, quando aplicável;
3. domínio e e-mails corporativos;
4. perfil comercial/ISV aprovado no provedor de telecom;
5. conta de produção no Supabase e no provedor de nuvem;
6. projeto de tradução com faturamento e limites de gasto;
7. conta Stripe da empresa;
8. Apple Developer e Google Play Console;
9. política de privacidade, termos de uso, política de mensagens e procedimento de suporte/abuso;
10. cadastro D-U-N-S caso a publicação seja feita como organização nas lojas.

O **EIN é gratuito quando solicitado diretamente ao IRS**. Sites intermediários podem cobrar por algo que o governo fornece sem taxa. O IRS também informa que a entidade deve ser formada no estado antes da solicitação do EIN quando se trata de LLC ou outra pessoa jurídica. Fonte: [IRS — Employer Identification Number](https://www.irs.gov/businesses/employer-identification-number).

O custo da empresa varia por estado. Como referência real, uma LLC na Flórida tem **US$ 125 em taxas obrigatórias de abertura** (US$ 100 de filing e US$ 25 de registered agent designation), relatório anual de **US$ 138,75** e multa de **US$ 400** se o relatório anual for entregue após o prazo de 1º de maio. Cópias e certificados opcionais elevam o total exibido no site. Fonte: [Florida Division of Corporations — Fees](https://dos.fl.gov/sunbiz/forms/fees/). Isso não inclui advogado, contador, agente registrado contratado ou impostos.

### 3.2 Cadastro de cada profissional no Flow

Ordem sugerida no aplicativo:

1. **Idioma da interface:** English, Español ou Português. Isso muda o aplicativo, não o idioma de cada cliente.
2. **Telefone pessoal de acesso:** código SMS de uso único. Depois, manter sessão segura e oferecer Face ID/Touch ID/biometria.
3. **Perfil público:** nome de exibição, foto, bio opcional, serviços, cidade/região, horário e meios de contato.
4. **Dados do negócio:** nome legal ou nome do proprietário, endereço real, tipo de entidade e pergunta objetiva “possui EIN?”.
5. **Ramo de cadastro 10DLC:**
   - sem EIN: Sole Proprietor;
   - com EIN e baixo volume: Low-Volume Standard;
   - maior volume ou múltiplos casos de uso: Standard.
6. **Uso das mensagens:** descrever atendimento, orçamento, confirmação e acompanhamento de trabalhos; fornecer mensagens de exemplo.
7. **Consentimento:** como o cliente inicia ou autoriza a conversa, texto de STOP/HELP, política de privacidade e termos.
8. **Escolha do número:** DDD/localidade, busca de números disponíveis e reserva.
9. **Envio para análise:** mostrar estado `em análise`, `aprovado`, `ação necessária` ou `reprovado`, sem prometer prazo fixo.
10. **Ativação:** associar o número à campanha aprovada e fazer um teste real de entrada e saída.

O aplicativo **não deve perguntar situação migratória**. Ela não é necessária ao funcionamento do produto. O cadastro regulatório Sole Proprietor da Twilio pede nome, endereço, telefone móvel elegível nos EUA/Canadá para OTP e e-mail válido; o telefone não pode ser um número CPaaS. Um telefone pode participar de no máximo três registros Sole Proprietor no ecossistema TCR. Veja os [dados exigidos pela Twilio](https://www.twilio.com/docs/messaging/compliance/a2p-10dlc/collect-business-info).

O e-mail regulatório não precisa virar credencial de login. O Flow continua passwordless, mas pode ser obrigado a coletar um e-mail de contato não descartável para enviar ao registro 10DLC. A interface deve explicar a finalidade e não fingir que esse campo é opcional quando o provedor o exige.

Esse detalhe pode bloquear usuários reais: o novo número do Flow **não pode ser usado para verificar o próprio cadastro**. É necessário um número móvel pessoal elegível. O onboarding deve validar isso cedo, antes de reservar ou cobrar um número.

### 3.3 Página pública gerada pelo Flow

Muitos profissionais não terão site. O Flow deve gerar uma página em `https://{dominio-da-flow}/p/{slug}` com:

- nome, foto, bio e serviços;
- área atendida e horários;
- formulário “pedir orçamento”;
- checkbox de consentimento desmarcado por padrão;
- aviso de frequência, tarifas de mensagem/dados e instruções STOP/HELP;
- links separados para privacidade e termos;
- registro de data, IP, versão do texto e origem do consentimento.

Essa página resolve três problemas: perfil público, geração de leads e evidência de opt-in para o cadastro da campanha. Ela não deve afirmar que o usuário tem licença ou certificação que ele não comprovou.

## 4. Estrutura multiempresa recomendada

A Twilio recomenda para ISVs a arquitetura com **uma subconta por cliente**, além de Messaging Services. Isso melhora isolamento, medição e suporte, e reduz o impacto quando uma empresa viola uma política. A orientação está na [documentação de onboarding para ISVs](https://www.twilio.com/docs/messaging/compliance/a2p-10dlc/onboarding-isv).

Para cada negócio, criar:

```text
business (tenant do Flow)
└── provider_subaccount
    ├── secondary_customer_profile
    ├── brand 10DLC
    ├── campaign 10DLC
    ├── messaging_service
    └── hosted_phone_number
```

Não usar um único cadastro ou número compartilhado por todos os negócios. A mensagem precisa identificar corretamente quem a está enviando, e uma reclamação de um cliente não pode derrubar a operação de todos os demais.

### Tabelas principais

Uma base inicial coerente:

```text
users
devices
businesses
memberships
business_profiles
compliance_profiles
phone_numbers
provider_accounts
contacts
conversations
conversation_languages
messages
message_parts
translations
consents
opt_out_events
jobs
job_payments
calendar_events
daily_business_metrics
billing_accounts
subscriptions
usage_counters
webhook_events
outbox_jobs
audit_logs
```

Regras importantes:

- toda tabela pertencente ao cliente recebe `business_id` e Row Level Security;
- `memberships` permite um dono e futuros membros da equipe sem duplicar o negócio;
- IDs do provedor, como Message SID, são únicos e indexados;
- mensagens são tratadas como eventos anexados, não registros sobrescritos;
- salvar o texto original e a tradução separadamente;
- cartões nunca entram no banco do Flow;
- dados regulatórios sensíveis têm acesso limitado, trilha de auditoria e campos criptografados quando necessário;
- o evento bruto do webhook é guardado separadamente do modelo de leitura;
- datas de trabalhos e mensagens ficam em UTC, com o fuso do negócio salvo à parte.

## 5. Fluxo técnico das mensagens e da tradução

### 5.1 Mensagem recebida

1. O cliente envia para o número Flow usando seu aplicativo comum.
2. O provedor faz `POST` no webhook do Flow.
3. O backend valida a assinatura do webhook. Na Twilio, validar `X-Twilio-Signature`; não confiar apenas em IP.
4. O backend grava o evento com chave idempotente baseada no ID da mensagem e responde rapidamente `2xx`.
5. Um job assíncrono normaliza remetente, destinatário, segmentos, mídia e estado.
6. O sistema localiza o `business_id`, contato e conversa.
7. Detecta o idioma. Não fixar o idioma por uma mensagem curta como “ok”; usar confiança mínima e, se necessário, duas ou três mensagens.
8. Salva `detected_language` no contato/conversa e traduz para o idioma da interface do profissional.
9. Salva original e tradução apenas uma vez.
10. Publica evento em tempo real e push notification.

### 5.2 Mensagem enviada

1. O profissional escreve no idioma dele.
2. Após uma pequena pausa, o aplicativo chama um endpoint de prévia de tradução.
3. A barra mostra claramente “será enviado em inglês/espanhol” e permite visualizar original e tradução.
4. Ao tocar em enviar, o backend refaz ou valida a tradução final. A prévia do celular não pode ser a autoridade.
5. O backend verifica opt-out, limite do plano, aprovação 10DLC, tamanho, quantidade estimada de segmentos e saldo.
6. Cria um `outbox_job` idempotente e envia pelo provedor.
7. Salva original, versão enviada, idioma, custo estimado e IDs do provedor.
8. Webhooks de status atualizam `queued`, `sent`, `delivered`, `undelivered` ou `failed`.

Se a tradução falhar, o padrão seguro é **não enviar silenciosamente o texto original** para um cliente que espera outro idioma. Mostrar o erro e oferecer “tentar novamente” ou “enviar no idioma original” como ação explícita.

### 5.3 STOP, START e HELP

STOP deve bloquear o envio imediatamente. START pode reativar quando permitido e HELP precisa responder com identificação e suporte. A Twilio possui [Advanced Opt-Out](https://www.twilio.com/docs/messaging/tutorials/advanced-opt-out), inclusive com respostas localizadas. O Flow ainda deve guardar o evento e a origem; não depender apenas do bloqueio do provedor.

Mensagens proativas precisam identificar o negócio e respeitar o consentimento. A [política de mensagens da Twilio](https://www.twilio.com/en-us/legal/messaging-policy), as [boas práticas da CTIA](https://api.ctia.org/wp-content/uploads/2023/05/230523-CTIA-Messaging-Principles-and-Best-Practices-FINAL.pdf) e as regras da FCC/TCPA devem orientar produto e suporte. Para marketing automatizado, a exigência de consentimento é mais rigorosa do que para uma conversa iniciada pelo próprio cliente.

## 6. Jobs, calendário e insights

Mensagens e jobs não devem ser a mesma entidade. Uma conversa pode gerar nenhum, um ou vários trabalhos.

Campos mínimos de `jobs`:

```text
id, business_id, contact_id, conversation_id
title, service_type, address
start_at, end_at, timezone
status: lead | quoted | confirmed | in_progress | completed | canceled
quoted_amount, final_amount, currency
payment_status: unpaid | partial | paid | refunded
notes, created_by, created_at, updated_at
```

O calendário calcula a bolinha numérica por dia a partir de jobs, não de mensagens. Um clique escolhe a primeira data; outro clique em data diferente fecha o intervalo; duplo clique ou ação “abrir dia” mostra o detalhe daquele dia. Em telas móveis, não depender exclusivamente de duplo toque: disponibilizar também botão ou menu acessível.

Os insights só devem chamar algo de “ganho” quando o job estiver concluído e, de preferência, pago. Separar:

- valor orçado;
- valor confirmado;
- receita concluída;
- receita recebida;
- valor em aberto;
- cancelamentos;
- quantidade de trabalhos;
- ticket médio;
- conversão de lead para job.

Para poucos clientes, consultas SQL agregadas bastam. Depois, gerar `daily_business_metrics` por job assíncrono para não recalcular toda a história cada vez que a tela abre.

## 7. Opções de provedor de mensagens

### Opção A — Twilio: recomendada para o MVP

Vantagens:

- documentação e APIs maduras;
- fluxo claro para ISV, Trust Hub, subcontas e Messaging Services;
- melhor material de suporte para erros de registro;
- facilita começar manualmente com 5–20 clientes e automatizar depois.

Desvantagens:

- custo unitário maior;
- suporte com prazo garantido é caro;
- diversas tarifas aparecem separadas: mensagem, operadora, número, campanha, imposto e eventualmente falha.

Preços públicos dos EUA consultados:

- número local: **US$ 1,15/mês**;
- SMS long code recebido ou enviado: **US$ 0,0083 por segmento**, antes da tarifa da operadora;
- MMS enviado: **US$ 0,022**; MMS recebido: **US$ 0,0165**, antes da tarifa da operadora;
- tarifa de operadora de SMS enviado: aproximadamente **US$ 0,0035–0,005 por segmento**, conforme a rede;
- processamento de mensagem que termina como `Failed`: **US$ 0,001**;
- suporte Developer: gratuito, sem prazo garantido;
- suporte Production: maior entre **US$ 250/mês** e **4% do gasto mensal**.

Fontes: [preços de SMS/MMS da Twilio nos EUA](https://www.twilio.com/en-us/sms/pricing/us) e [planos de suporte da Twilio](https://www.twilio.com/en-us/support-plans).

### Opção B — Telnyx: melhor candidata para reduzir custo

Vantagens:

- SMS local base de **US$ 0,004 por segmento**, antes da operadora;
- número local a partir de **US$ 1/mês**, mais **US$ 0,10/mês** de capacidade SMS/MMS;
- MMS base de **US$ 0,015 enviado** e **US$ 0,005 recebido**;
- APIs de 10DLC para parceiros/ISVs.

Desvantagens:

- a equipe assume mais trabalho de telecom, tratamento de estados e suporte;
- reprovar e reenviar campanha pode gerar outra taxa de análise;
- compromisso inicial de três meses em algumas taxas de campanha.

10DLC público:

- brand: **US$ 4,50**;
- análise de campanha: **US$ 15 por envio para análise**;
- campanha Sole Proprietor: **US$ 2/mês**;
- Low Volume Mixed: **US$ 1,50/mês**;
- Standard: **US$ 10/mês**.

Fontes: [Telnyx Messaging Pricing](https://telnyx.com/pricing/messaging), [Telnyx Number Pricing](https://telnyx.com/pricing/numbers), [Telnyx 10DLC Fees](https://support.telnyx.com/en/articles/5634625-10dlc-fees-and-charges) e [onboarding de ISV da Telnyx](https://developers.telnyx.com/docs/messaging/10dlc/isv-reseller-onboarding/index).

### Opção C — Bandwidth: candidata para escala/contrato

Vantagens:

- perfil mais próximo de operadora e foco em grande volume;
- preço público base de SMS 10DLC enviado de **US$ 0,006** e MMS enviado de **US$ 0,015**;
- opção interessante quando a Flow tiver volume previsível e capacidade operacional.

Desvantagens:

- parte do preço completo, números, suporte e compromissos pode exigir cotação;
- menos adequada para uma equipe pequena testar rapidamente;
- campanha Sole Proprietor pública custa **US$ 4/mês**, acima de Twilio/Telnyx;
- compromisso inicial de três meses.

Fontes: [Bandwidth Pricing](https://www.bandwidth.com/pricing/) e [Bandwidth 10DLC Fees](https://www.bandwidth.com/support/en/articles/12823086-10dlc-fees).

### Escolha prática

| Critério | Twilio | Telnyx | Bandwidth |
|---|---:|---:|---:|
| Velocidade para MVP | melhor | boa | menor |
| Custo unitário | maior | menor | competitivo, porém incompleto sem cotação |
| Documentação ISV | excelente | boa | voltada a operações maiores |
| Suporte garantido barato | não | confirmar contrato | confirmar contrato |
| Recomendação | piloto e primeiros clientes | teste paralelo e migração por custo | negociar após escala |

Implementar uma interface como:

```ts
interface MessagingProvider {
  provisionTenant(input: TenantComplianceInput): Promise<ProviderTenant>;
  searchNumbers(areaCode: string): Promise<AvailableNumber[]>;
  buyNumber(input: BuyNumberInput): Promise<HostedNumber>;
  registerCampaign(input: CampaignInput): Promise<Campaign>;
  sendMessage(input: SendMessageInput): Promise<ProviderMessage>;
  verifyWebhook(request: RawWebhookRequest): boolean;
  normalizeWebhook(request: RawWebhookRequest): ProviderEvent;
}
```

Nunca espalhar chamadas diretas da Twilio pelo aplicativo inteiro. Toda dependência do provedor deve ficar atrás desse módulo.

## 8. 10DLC, toll-free e short code

### 10DLC local — escolha recomendada

É um número local de dez dígitos, adequado à identidade de uma pequena empresa. Cada negócio registra marca e campanha e associa o próprio número.

Na Twilio:

- Sole Proprietor: **US$ 4** de brand uma vez, **US$ 15** de análise uma vez e **US$ 2/mês** por campanha;
- Low-Volume Standard: **US$ 4** de brand, **US$ 15** de análise e **US$ 1,50–10/mês**, conforme campanha;
- Standard: **US$ 44** de brand, **US$ 15** de análise e **US$ 1,50–10/mês**;
- Sole Proprietor: um número, uma campanha, limite informado de menos de 1.000 mensagens/dia na T-Mobile.

Fonte: [Twilio A2P 10DLC](https://www.twilio.com/en-us/phone-numbers/a2p-10dlc).

### Toll-free — alternativa, não atalho

Um número 800/888 pode funcionar, mas perde o aspecto local. A verificação também é obrigatória antes do envio para EUA/Canadá. Na Twilio, o número custa **US$ 2,15/mês**, além das mensagens. A partir de 15 de setembro de 2026, a Twilio exige URLs separadas de política de privacidade e termos na verificação toll-free. Fontes: [onboarding toll-free](https://www.twilio.com/docs/messaging/compliance/toll-free/console-onboarding) e [dados obrigatórios](https://help.twilio.com/hc/en-us/articles/13264118705051-Required-Information-for-Toll-Free-Verification).

### Short code — não usar no MVP

O aluguel público da Twilio é **US$ 1.000/mês** para número aleatório ou **US$ 1.500/mês** para vanity, além de configuração, mensagens e análise. Serve para grande volume, não para um número individual por profissional.

### O que acontece se o cliente ligar para o número

Muitos números locais também têm capacidade de voz. Ignorar ligações criaria uma experiência ruim: o cliente vê um número e naturalmente pode tocar em “ligar”. Para o MVP, escolher explicitamente uma destas políticas:

1. **mensagem gravada + voicemail:** mais simples; guardar o áudio, notificar o profissional e permitir retorno pelo telefone pessoal sem revelar esse número, quando o produto suportar chamadas;
2. **encaminhamento para o telefone pessoal:** rápido, porém cobra duas pernas da chamada e pode expor o número pessoal dependendo da implementação;
3. **voz dentro do app:** melhor experiência futura, mas exige VoIP, permissões, tratamento de áudio, estados de chamada e muito mais teste.

Na Twilio, chamada recebida em número local custa **US$ 0,0085/minuto**. Encaminhar para outro número local americano soma a perna de saída de **US$ 0,014/minuto**, ficando em torno de US$ 0,0225/minuto antes de extras. Gravação custa US$ 0,0025/minuto e armazenamento da gravação US$ 0,0005 por minuto/mês. Fonte: [Twilio Voice Pricing — United States](https://www.twilio.com/en-us/voice/pricing/us).

A recomendação é lançar com aviso bilíngue/trilíngue curto e voicemail, deixando encaminhamento e voz no app para uma fase medida. Informar no custo do plano que minutos de voz não estão incluídos na simulação de SMS deste documento.

## 9. Autenticação sem senha

O modelo correto é:

```text
telefone pessoal → OTP SMS → access/refresh token → biometria local nas próximas aberturas
```

Não enviar OTP em toda abertura. Renovar a sessão com refresh token e pedir novo código apenas em aparelho novo, sessão revogada ou alteração sensível.

Telefone sem senha cria um risco próprio: o usuário pode perder o chip e números podem ser reciclados pela operadora. Depois do primeiro acesso, gerar um **código de recuperação** que o usuário possa guardar fora do celular, permitir um segundo aparelho confiável e exigir aparelho já autenticado ou revisão de suporte para mudar o número de login. Biometria protege a sessão local; ela não substitui a identidade no servidor.

### Alternativas

**Twilio Verify**

- **US$ 0,05 por verificação concluída**;
- mais **US$ 0,0083 por tentativa SMS nos EUA**;
- uma verificação bem-sucedida em uma tentativa custa aproximadamente **US$ 0,0583**, antes de eventuais tarifas aplicáveis.

Fonte: [Twilio Verify Pricing](https://www.twilio.com/en-us/verify/pricing).

**Google Identity Platform/Firebase Phone Auth**

- EUA: **US$ 0,01 por SMS**;
- primeiros dez SMS por dia sem cobrança;
- pode sair mais barato, mas cria mais uma plataforma crítica na arquitetura.

Fonte: [Identity Platform Pricing](https://cloud.google.com/identity-platform/pricing).

**Supabase Phone Auth**

- fornece sessão, usuários e integração com o banco;
- o SMS ainda precisa ser enviado por um provedor externo; não é “SMS gratuito”;
- exige CAPTCHA, limites por IP/telefone/dispositivo e alertas de custo.

Fonte: [Supabase Phone Login](https://supabase.com/docs/guides/auth/phone-login).

Recomendação: usar Supabase Auth com provedor SMS no MVP, mas colocar orçamento diário e proteção contra **SMS pumping**. Se a diferença de custo ficar relevante, avaliar Firebase Phone Auth ou um serviço próprio apoiado no Twilio Verify. Não usar o mesmo número comercial do Flow como telefone de login.

## 10. Banco, backend e infraestrutura

### Recomendação: Supabase + Cloud Run

O Supabase Pro começa em **US$ 25/mês** e inclui 100 mil MAU, banco de 8 GB, 250 GB de egress, 100 GB de arquivos e backups diários mantidos por sete dias. Excedentes incluem banco a US$ 0,125/GB, egress a US$ 0,09/GB e armazenamento de arquivos a aproximadamente US$ 0,0213/GB. Fonte: [Supabase Pricing](https://supabase.com/pricing) e [documentação de billing](https://supabase.com/docs/guides/platform/billing-on-supabase).

Pontos importantes que não aparecem no “US$ 25”:

- Point-in-Time Recovery é adicional;
- Log Drains custam à parte;
- ambientes de staging e produção podem exigir projetos separados;
- backups do provedor não substituem exportação testada e plano de recuperação;
- mídia de MMS pode aumentar armazenamento e egress rapidamente.

O Cloud Run recebe webhooks e executa APIs. Em baixo volume pode ficar dentro ou perto do free tier, mas logging, rede, build, Artifact Registry, jobs e filas têm cobranças próprias. Não orçar produção como “zero para sempre”. Reservar **US$ 10–50/mês** no piloto para backend, filas, logs e pequenos excedentes, acompanhando a fatura real.

Preços e franquias oficiais ficam em [Cloud Run Pricing](https://cloud.google.com/run/pricing). Para push, o Firebase Cloud Messaging é oferecido sem custo de uso; no iOS, o acesso a APNs acompanha a conta Apple Developer. Fonte: [Firebase Cloud Messaging](https://firebase.google.com/products/cloud-messaging).

### Firebase completo

É uma alternativa rápida para aplicativo mobile, push, autenticação e funções. O problema para o Flow é o modelo relacional: conversas, jobs, pagamentos, membros, métricas e regras por empresa combinam naturalmente com PostgreSQL. Firestore cobra leituras, escritas, armazenamento, tráfego e algumas leituras de índices; consultas mal desenhadas podem gerar custos menos previsíveis. Fonte: [Firebase Pricing](https://firebase.google.com/pricing).

### Neon + serviços separados

Neon é um bom PostgreSQL serverless e o plano Launch tem uso típico anunciado a partir de aproximadamente US$ 15/mês, cobrando compute e armazenamento. Porém, seria necessário montar autenticação, arquivos, realtime e políticas com outros serviços. Fonte: [Neon Pricing](https://neon.com/pricing). Vale mais quando a equipe deseja infraestrutura modular e já domina esse ecossistema.

## 11. Tradução automática

### Provedores

| Provedor | Preço público relevante | Observação |
|---|---:|---|
| Google Cloud Translation NMT | primeiros 500 mil caracteres/mês cobertos por crédito de US$ 10; depois US$ 20/milhão | detecção de idioma incluída com tradução |
| AWS Translate | US$ 15/milhão de caracteres | 2 milhões/mês grátis por 12 meses para novas contas elegíveis |
| DeepL API | planos atuais Developer/Growth e controle de gastos | preço final em USD depende do plano/conta; confirmar no console antes de decidir |

Fontes: [Google Cloud Translation Pricing](https://cloud.google.com/products/translate/pricing), [Amazon Translate Pricing](https://aws.amazon.com/translate/pricing/) e [DeepL API Plans](https://support.deepl.com/hc/en-us/articles/360021200939-DeepL-API-plans).

Google custa um pouco mais que AWS, mas detecção e tradução ficam numa integração só. Para o primeiro piloto, a diferença é pequena: 100 mil caracteres custam **US$ 2 no Google** ou **US$ 1,50 na AWS**, depois de esgotada a franquia aplicável.

### Política por conversa

- `ui_language`: idioma do aplicativo do profissional;
- `contact_language`: idioma detectado e confirmado daquele contato;
- `detection_confidence`: confiança;
- `original_body`: texto recebido ou escrito;
- `translated_body`: texto mostrado/enviado;
- `translation_provider`, `model`, `version` e `translated_at`.

Não traduzir novamente toda vez que o chat abre. Traduzir uma vez, guardar o resultado e permitir correção manual. A correção não apaga o original.

Para privacidade e custo, enviar ao tradutor apenas o corpo necessário; não mandar agenda inteira, documentos ou contexto pessoal sem necessidade. Criar filtros para números de cartão, documentos e segredos quando possível.

## 12. O custo escondido dos segmentos

SMS não é cobrado simplesmente por “mensagem”. Em GSM-7:

- até 160 caracteres: 1 segmento;
- mensagem concatenada: 153 caracteres úteis por segmento.

Em Unicode/UCS-2:

- até 70 caracteres: 1 segmento;
- mensagem concatenada: 67 caracteres úteis por segmento.

Um emoji ou um caractere fora de GSM-7 pode colocar a mensagem inteira em Unicode. Uma mensagem de 250 caracteres seria aproximadamente dois segmentos em GSM-7, mas quatro em Unicode. Fontes: [Twilio — SMS Character Limit](https://www.twilio.com/docs/glossary/what-sms-character-limit) e [Telnyx — Message Encoding](https://developers.telnyx.com/docs/messaging/messages/message-encoding).

Consequências para o produto:

- calcular segmentos **depois** da tradução;
- exibir internamente número de segmentos e custo previsto;
- manter respostas traduzidas curtas;
- testar português e espanhol com acentos e pontuação real;
- não prometer que 1.000 “mensagens” equivalem a 1.000 segmentos;
- cobrar franquia e excedente por segmento ou transformar segmentos em créditos claros.

## 13. Modelo de custos honesto

### 13.1 Custos fixos de início

| Item | Valor público/estimativa | Observação |
|---|---:|---|
| Apple Developer | US$ 99/ano | [Apple Developer Program](https://developer.apple.com/programs/whats-included/) |
| Google Play Console | US$ 25 uma vez | [Android developer registration](https://support.google.com/android-developer-console/answer/16604405?hl=en) |
| Supabase Pro | a partir de US$ 25/mês | produção; staging pode custar adicional |
| Cloud backend/filas/logs | reservar US$ 10–50/mês no piloto | estimativa, depende de tráfego e retenção |
| Domínio/e-mail | cotar | varia por registrador e quantidade de caixas |
| LLC/EIN | varia por estado; EIN US$ 0 | Florida LLC: US$ 125 obrigatório como referência |
| Jurídico, privacidade e telecom | reservar verba separada | preço não é padronizado; revisão profissional pode superar todo o gasto inicial com APIs |
| Dispositivos de teste | não incluído | pelo menos um iPhone e dois Android reais de faixas diferentes |

O maior custo do MVP normalmente será **tempo da equipe**, não infraestrutura. Mesmo com três amigos programando sem salário imediato, existe custo econômico de meses de trabalho, testes, atendimento, correções de loja e plantão. Não apresentar a investidores ou sócios um orçamento que conte esse trabalho como se valesse zero.

### 13.2 Custos fixos por cliente na Twilio, usando Sole Proprietor

| Item | Custo |
|---|---:|
| Número local | US$ 1,15/mês |
| Campanha Sole Proprietor | US$ 2,00/mês |
| Brand | US$ 4,00 uma vez |
| Análise da campanha | US$ 15,00 uma vez |
| Total recorrente antes de mensagens | **US$ 3,15/mês** |
| Total inicial regulatório | **US$ 19,00**, além do número e uso |

Durante análise, o número reservado continua gerando aluguel. Reprovação pode causar retrabalho e, dependendo do provedor/reenvio, nova taxa. Por isso, uma taxa de ativação transparente é mais segura do que absorver infinitas tentativas.

### 13.3 Hipóteses usadas na simulação

As contas abaixo são estimativas conservadoras para Twilio:

- SMS: US$ 0,0083 base + **US$ 0,0035 de média estimada de operadora** = US$ 0,0118 por segmento;
- MMS: média entre entrada e saída + US$ 0,009 estimados de operadora = aproximadamente US$ 0,02825 por MMS;
- tradução Google: US$ 20/milhão, sem descontar a franquia compartilhada;
- uma verificação bem-sucedida Twilio Verify por mês: US$ 0,0583;
- infraestrutura compartilhada alocada: US$ 0,50–2,00 por negócio;
- impostos, suporte humano, estornos e custo de engenharia não incluídos.

| Uso mensal por negócio | Componentes | APIs antes de infra/pagamento | Com infra compartilhada |
|---|---|---:|---:|
| Leve | 200 segmentos SMS, 10 MMS, 30 mil caracteres | **US$ 6,45** | **US$ 6,95–8,45** |
| Médio | 1.000 segmentos SMS, 20 MMS, 120 mil caracteres | **US$ 17,97** | **US$ 18,47–19,97** |
| Intenso | 3.000 segmentos SMS, 60 MMS, 360 mil caracteres | **US$ 47,50** | **US$ 48,00–49,50** |

Esses números ainda podem crescer por:

- mensagens Unicode/multipartes;
- mais de uma tentativa de OTP;
- impostos de telecom e sales tax;
- tentativa de envio que falha;
- mídia grande e egress;
- suporte pago de US$ 250/mês;
- fraude, spam, testes automáticos mal configurados e loops de webhook.

A própria Twilio informa que impostos e tributos de telecom dependem do endereço de serviço e não podem ser estimados com precisão antecipadamente. Eles aparecem separados na fatura. Fonte: [Twilio — US sales and telecommunication taxes](https://help.twilio.com/articles/223135747-Does-Twilio-Charge-US-Sales-or-Telecommunication-Taxes-).

### 13.4 Comparação aproximada no cenário médio

Usando as mesmas 1.000 unidades de SMS, 20 MMS e 120 mil caracteres:

- **Twilio:** aproximadamente US$ 18,47–19,97 por negócio com infraestrutura compartilhada, antes de cobrança, impostos e suporte humano;
- **Telnyx:** aproximadamente US$ 13,44–14,94, usando US$ 0,003 como média estimada de tarifa SMS de operadora;
- **Bandwidth:** não é responsável publicar total fechado sem cotação do número, entrada, suporte e contrato; o preço base sugere valor entre os dois, mas a campanha Sole Proprietor é mais cara.

Telnyx poderia economizar cerca de **US$ 5 por negócio/mês** nesse exemplo. Com 20 clientes, a economia de aproximadamente US$ 100/mês talvez não pague uma migração complicada. Com centenas, passa a justificar integração e negociação. A decisão deve usar três faturas reais do piloto, não somente a tabela comercial.

### 13.5 Stripe e lojas

No Stripe dos EUA, cartão doméstico custa **2,9% + US$ 0,30**. Stripe Billing no modo pay-as-you-go acrescenta **0,7% do volume de billing**. Uma assinatura de:

- US$ 29 custa cerca de **US$ 1,34** em processamento + Billing;
- US$ 49 custa cerca de **US$ 2,06**;
- US$ 79 custa cerca de **US$ 3,14**.

Cartão internacional acrescenta 1,5% e conversão pode acrescentar 1%. Uma disputa recebida custa **US$ 15**, e contestá-la manualmente gera outra taxa de US$ 15, devolvida se a disputa for vencida. Fontes: [Stripe Pricing](https://stripe.com/pricing) e [Stripe Billing Pricing](https://stripe.com/billing/pricing).

As regras das lojas mudaram significativamente nos EUA em 2026. A Apple mantém programa de 15% para pequenos negócios elegíveis e possui regras específicas para links externos no storefront americano. O Google começou uma nova estrutura nos EUA em junho de 2026, com combinações de serviço, billing e alternativas que exigem cadastro e relatórios. Fontes: [Apple Small Business Program](https://developer.apple.com/app-store/small-business-program/), [Apple App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/) e [mudanças do Google Play nos EUA](https://support.google.com/googleplay/android-developer/answer/16954621).

Para planejar sem esconder risco:

- checkout web/Stripe: reservar aproximadamente **3,6% + US$ 0,30**, mais impostos, disputas e cartões internacionais;
- compra processada pela loja: reservar **10–15% ou mais**, conforme programa e método;
- antes de publicar o botão de assinatura dentro do app, fazer revisão atual das duas políticas;
- não construir a margem supondo que a loja necessariamente cobrará zero.

### 13.6 Preço de venda sugerido para teste

Não é uma decisão final, mas um ponto de partida calculável:

| Plano de teste | Preço | Franquia sugerida | Observação |
|---|---:|---|---|
| Starter | US$ 29/mês | 300 segmentos SMS + 10 MMS | adequado a uso leve; margem desaparece se vendido como ilimitado |
| Pro | US$ 49/mês | 1.000 segmentos SMS + 25 MMS | cenário principal |
| Plus | US$ 89/mês | 3.000 segmentos SMS + 60 MMS | o cenário intenso a US$ 79 deixaria pouca margem para suporte e impostos |

Tradução pode ser incluída com uso justo, porque seu custo é menor que telecom. O excedente precisa cobrir mensagem, tarifa da operadora, tradução, imposto variável e margem. Como ponto inicial de teste, algo como **US$ 0,03 por segmento SMS excedente** e **US$ 0,08 por MMS excedente** cria margem de segurança, mas deve ser recalculado com faturas reais.

Uma taxa de ativação de **US$ 29** pode cobrir brand, análise de campanha, número durante aprovação e suporte cadastral. Ela deve ser explicada ao usuário e possuir regra clara de reembolso se o Flow, e não o cliente, for responsável pela falha.

## 14. Custos que normalmente ficam escondidos

1. **Carrier fees:** adicionais ao preço base e diferentes por operadora.
2. **Segmentação:** uma mensagem visual pode custar vários segmentos.
3. **Impostos de telecom:** variam por endereço e mês.
4. **Número durante análise:** o aluguel corre mesmo sem campanha aprovada.
5. **Reanálise de campanha:** erros de texto, consentimento ou site geram retrabalho e possível nova taxa.
6. **Compromisso mínimo:** alguns provedores cobram os primeiros três meses de campanha.
7. **Suporte garantido:** na Twilio começa em US$ 250/mês.
8. **Falhas e tentativas:** OTPs e algumas mensagens falhas ainda geram custo.
9. **Fraude/SMS pumping:** bots podem consumir centenas de dólares em OTP em horas.
10. **Chargebacks:** Stripe cobra taxas além de retirar temporariamente ou definitivamente a receita.
11. **Mídia:** MMS, armazenamento, download e backup têm custos diferentes.
12. **Logs:** guardar corpos de webhook e logs para sempre é caro e perigoso para privacidade.
13. **Ambientes:** produção, staging, testes e CI podem multiplicar o custo mínimo.
14. **Lojas:** comissão, verificação da conta e testes obrigatórios podem atrasar lançamento.
15. **Atendimento:** alguém precisará resolver campanha reprovada, número suspenso, cliente bloqueado e cobrança contestada.
16. **Portabilidade:** mover número depois envolve documentos, tempo e suporte; não prometer no MVP.
17. **Compliance contínuo:** política e templates precisam acompanhar novos casos de uso e mudanças das operadoras.
18. **Câmbio:** se a empresa pagar fornecedores em USD e receber em outra moeda, existe spread e risco cambial.
19. **Reservas:** reembolsos, multas e incidentes não aparecem no custo feliz da API.
20. **Chamadas inesperadas:** um número comercial também recebe ligações; voicemail, encaminhamento, gravação e transcrição geram custo por minuto.

O contrato deve dizer claramente que o número fica tecnicamente na conta de provedor da Flow, em que condições pode ser portado para fora e o que acontece no cancelamento. Para um pequeno negócio, perder o número significa perder clientes; tratá-lo como um ativo descartável cria dependência injusta e risco reputacional.

## 15. Segurança e confiabilidade mínimas

### Webhooks

- validar assinatura do provedor em todo request; a Twilio documenta o processo em [Webhooks Security](https://www.twilio.com/docs/usage/webhooks/getting-started-twilio-webhooks);
- responder rapidamente e processar em fila;
- deduplicar pelo ID do evento/mensagem;
- aceitar eventos fora de ordem;
- usar retries com backoff e dead-letter queue;
- nunca logar token, corpo inteiro ou dados pessoais desnecessariamente.

### Acesso e dados

- RLS por `business_id`;
- service role apenas no backend;
- segredos no Secret Manager, nunca no aplicativo;
- criptografia em trânsito e em repouso;
- trilha de auditoria para leitura/exportação de conversas;
- retenção definida para mensagens, mídia e logs;
- exportação e exclusão por negócio;
- backups restaurados em teste, não apenas “backup ativado”;
- MFA para fundadores e consoles de produção;
- ambientes e chaves separados.

### Abuso

- limite de OTP por telefone, IP, dispositivo e país;
- CAPTCHA no onboarding;
- limite diário de mensagens por tenant;
- bloqueio de URLs suspeitas e padrões de spam;
- alertas de salto de custo;
- botão interno para suspender somente uma subconta;
- revisão humana para campanha e primeiro envio em massa;
- nunca permitir upload de lista e disparo indiscriminado no MVP.

## 16. O que pode falhar e como reagir

| Falha | Causa provável | Tratamento correto |
|---|---|---|
| Sole Proprietor não verifica | celular não elegível, reutilizado demais ou dados inconsistentes | validar telefone cedo; explicar correção; oferecer fluxo com EIN quando aplicável |
| Campanha 10DLC reprovada | opt-in fraco, site incompleto, exemplos incompatíveis | checklist automático, página pública e revisão humana antes do envio |
| Número indisponível | inventário por DDD muda | oferecer três DDDs próximos e nunca prometer um número antes da compra |
| Mensagem duplicada | retry do webhook | idempotência por ID do provedor |
| Estado volta no tempo | callbacks fora de ordem | máquina de estados e timestamps do provedor |
| Tradução errada | texto curto, gíria ou detecção fraca | confiança, contexto limitado, edição e exibição do original |
| Tradução lenta | timeout do provedor | fila, retry e ação explícita; não enviar original silenciosamente |
| Fatura explode | Unicode, loop, spam ou OTP attack | limites, estimativa por segmento e alertas em tempo real |
| STOP ignorado | estado apenas local ou race condition | bloqueio local + provedor antes do envio |
| Provedor fora do ar | incidente regional/API | status page, fila, retry; segundo provedor apenas depois de provar necessidade |
| App sem internet | usuário tenta enviar offline | salvar rascunho; mostrar pendente; backend é a autoridade do envio |
| Assinatura vencida | cartão falha | período de tolerância, mensagens recebidas visíveis e envio restrito com aviso claro |
| Loja rejeita app | login de teste, privacidade ou pagamento fora da regra | conta de revisão, dados de demonstração, política dentro do app e auditoria pré-submissão |

## 17. Plano de execução em fases

### Fase 0 — prova interna, 2–3 semanas

- um número de teste da própria Flow;
- receber/enviar SMS;
- webhook assinado e idempotente;
- conversa com original + tradução;
- composer com prévia antes de enviar;
- criação manual de job a partir do chat;
- calendário e insight básico;
- nenhuma venda e nenhum número compartilhado com usuário externo.

Objetivo: provar o ciclo técnico, custos por segmento e qualidade da tradução.

### Fase 1 — piloto fechado, 5–20 negócios

- conta principal ISV aprovada;
- subconta e Messaging Service por negócio;
- onboarding Sole Proprietor e Low-Volume Standard;
- processo ainda parcialmente manual para entender reprovações;
- página pública/opt-in;
- assinatura web Stripe;
- limites de uso e dashboard interno de custos;
- suporte humano direto.

Objetivo: descobrir o custo e os bloqueios reais. Não automatizar um processo regulatório que a equipe ainda não entendeu.

### Fase 2 — produto comercial

- automação de cadastro via APIs;
- fila durável e dead-letter queue;
- painel interno de compliance e suporte;
- cobrança por franquia/excedente;
- métricas de entrega, tradução, job e receita;
- testes de restauração e resposta a incidentes;
- revisão jurídica e de lojas.

### Fase 3 — escala

- integração Telnyx em paralelo;
- migração por tenant, não big bang;
- negociação de volume com dois provedores;
- portabilidade de número;
- voz/voicemail, se houver demanda comprovada;
- RCS somente após avaliar cobertura, cadastro e fallback SMS;
- equipe, permissões e múltiplos números para negócios maiores.

## 18. Decisões que a equipe deve tomar antes de programar produção

1. Flutter ou React Native, usando a experiência real da equipe como critério principal.
2. Supabase Auth + provedor SMS ou Firebase Phone Auth.
3. Twilio como provedor inicial e abstração obrigatória para Telnyx.
4. Região dos dados e política de retenção.
5. Quais campos de perfil serão públicos.
6. Definição exata do opt-in e textos de exemplo da campanha.
7. Franquia por plano em **segmentos**, não mensagens visuais.
8. Regra de ativação, reprovação e reembolso.
9. Quem assume suporte regulatório e incidentes.
10. Critério para um job contar como receita no Insight.

## 19. Recomendação final

Começar com **Twilio + Supabase + Cloud Run + Google Translation + Stripe**, num piloto fechado de até 20 negócios. Essa combinação não é a de menor centavo por SMS, mas reduz risco de implementação e dá à equipe documentação suficiente para aprender o fluxo regulatório.

Desde o primeiro commit, separar telecom por interface e guardar custo por evento. Depois de três faturas completas e pelo menos 50 negócios ativos, comparar a economia real de Telnyx. Se a diferença pagar o desenvolvimento, suporte e risco da migração, mover tenants gradualmente.

O orçamento saudável não é “US$ 25 de banco e alguns centavos por SMS”. No cenário médio, o custo variável direto pode chegar perto de **US$ 20 por negócio/mês antes de Stripe, impostos, atendimento e mão de obra**. Por isso, US$ 49 é um ponto de teste mais coerente para o plano principal do que US$ 19 ou um plano ilimitado.

O produto continua viável porque o valor para o profissional não é apenas SMS: é tradução, organização de clientes, jobs, agenda, receita e redução de trabalho administrativo. A margem precisa pagar essa operação inteira, não só a API.
