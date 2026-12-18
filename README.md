# artsy.finance — ERP sob medida para indústria de decoração

**Vendas, produção, estoque, financeiro e fiscal** em um só sistema. ERP web feito sob medida que roda a operação inteira da **Artsy**, empresa de papel de parede, tecidos e adesivos decorativos: do orçamento enviado no WhatsApp até a nota fiscal, a produção na impressora, a entrega e a conciliação do dinheiro no banco.

`EM PRODUÇÃO` · Está **em uso diário** pela equipe (vendas, criação, produção, administrativo e direção), com perfis de acesso para cada função.

> **Sobre as imagens:** todas as capturas vêm do sistema real, rodando com um **banco de demonstração preenchido com dados fictícios**. Nomes, valores, CPFs e telefones são inventados, e os documentos e telefones aparecem mascarados. Nenhum dado de cliente ou da empresa aparece aqui.
>
> **Código-fonte:** o repositório do sistema é privado. Esta página é só uma vitrine do produto, da arquitetura e das práticas de segurança.

![Visão geral](docs/screenshots/01-painel.png)

---

## Sumário
- [O que o sistema faz](#o-que-o-sistema-faz)
- [Integração com bancos e meios de pagamento (somente consulta)](#integração-com-bancos-e-meios-de-pagamento-somente-consulta)
- [Telas](#telas)
- [Arquitetura](#arquitetura)
- [Segurança](#segurança)
- [Integrações](#integrações)
- [Números do projeto](#números-do-projeto)

---

## O que o sistema faz

| Área | Principais recursos |
|---|---|
| **Comercial** | Orçamentos com cálculo por m² (largura × altura × peças), frete, PDF com a marca da empresa; orçamento aprovado vira **ordem de serviço (OS)**; "colar dados do pedido" (o sistema lê a ficha e o orçamento vindos do WhatsApp e preenche cliente e itens); clientes com vários endereços; comissão (RT) e crédito de arquitetos. **Desconto acima do limite vai para aprovação** do gestor antes de a venda entrar; numeração de venda que **nunca grava uma venda por cima de outra** (reenviar a mesma venda não duplica); brinde; pagamento dividido em mais de uma forma na OS; **meta semanal de vendas** no painel inicial. |
| **Produção** | Quadro kanban por etapa (arte → arte aprovada → fila de impressão → imprimindo → refile → aguardando envio → em rota → entregue), prazos e atrasos, devolução para a arte com motivo, fila de artes por designer, leitura automática dos trabalhos das impressoras HP Latex, estoque de rolos (o rolo que acabou não recebe mais impressão) e aplicadores parceiros. **Quadro de cards ligado ao Trello nos dois sentidos**: o que muda lá aparece aqui em segundos e o que se faz aqui vai para o Trello; comentários, etiquetas, checklist, imagens e PDF (guardados só no Trello); o card fica ligado ao orçamento ou à venda; só a direção e a produção movem e arquivam cards. |
| **Logística** | Integração com o **Melhor Envio**: cotação de frete entre transportadoras, compra da etiqueta com confirmação de quem compra, etiqueta (4×6) e DANFE impressos juntos, **rastreio automático** de todos os envios e romaneios de coleta. **Mapa dos rastreios** em tempo real: cada envio anda no mapa do ponto de partida até o destino, com filtros por situação, transportadora e período, busca por cliente ou código, gráfico de envios por região e filtro "Onde" (continente, país, região, estado ou cidade) que destaca só o lugar escolhido; a lista ao lado mostra onde o pacote está, o destino e se está **no prazo ou atrasado**. Acompanhamento do frete (cobrado do cliente × custo real). |
| **Fiscal** | **NF-e** (nota de produto) e **NFS-e Nacional** (nota de serviço) por OS, independentes: dá para adiantar uma e emitir a outra depois. O sistema mostra **quais notas cada pedido precisa** e confere o que falta antes de emitir (CPF, endereço, NCM). Emissão automática na finalização da OS ou na expedição, com nova tentativa em falhas da Receita e pausa automática. Carta de correção, cancelamento, download em ZIP e fila de impressão. |
| **Financeiro** | Fluxo de caixa realizado e previsto, contas a receber (parcelas de cartão por adquirente), contas a pagar com **leitura de boleto em PDF/imagem (OCR)**, antecipação, **conciliação bancária automática** (Banco do Brasil, Pagar.me e e-Rede pela API, só consulta; Itaú e repasses da Rede por extrato enquanto a integração por API é implantada), estornos e chargebacks. |
| **Relatórios** | Relatório de vendas por mês e por vendedora (m² de papel, metros de tecido), **DRE gerencial**, gastos por categoria. Exporta PDF e Excel. |
| **Equipe** | **Chat interno** (conversas de duas pessoas, grupo geral e grupos, arquivos, mensagens de voz e foto de cada pessoa) e **quadro de avisos** para todos, para um setor ou para uma pessoa, mostrando quem já leu. |
| **Gestão** | Usuários, perfis de acesso por área com exceções por pessoa, auditoria de ações, atualização em tempo real entre as telas abertas e instalação como aplicativo (PWA). |

---

## Integração com bancos e meios de pagamento (somente consulta)

O sistema lê os dados direto do banco e dos meios de pagamento e confere sozinho o que entrou e o que saiu. **Ele só consulta: não faz pagamentos, PIX, transferências, estornos nem antecipações.** As integrações foram pensadas para que, mesmo no pior caso, ninguém consiga movimentar dinheiro pelo sistema.

| Integração | Como | Situação |
|---|---|---|
| **Banco do Brasil** | API oficial de Extratos (OAuth 2.0 + certificado A1 via mTLS) | ✅ Em produção |
| **Pagar.me** | API (vendas, parcelas, estornos, chargebacks, saldo e transferências) | ✅ Em produção |
| **Rede · e-Rede** | API (OAuth 2.0): confere cada pagamento com cartão | ✅ Em produção |
| **Rede · vendas e repasses** | Portal, por agente da loja, só leitura | 🔄 Migrando para a API |
| **Itaú** | Arquivo de extrato (OFX, CSV ou Excel) | 🔄 Migrando para a API |

**Banco do Brasil, pela API oficial de Extratos**
- A cada **30 minutos** o servidor busca os lançamentos dos últimos dias e grava os novos.
- Acesso **somente leitura**: OAuth 2.0 com o escopo de extrato (`extrato-info`). O código só usa a consulta de extrato (`GET`) e não chama nenhuma API de pagamento, PIX ou transferência.
- Conexão com **certificado digital A1 da empresa (mTLS)**. O certificado e as credenciais ficam só nos segredos do servidor e nunca chegam ao navegador.
- Cada lançamento tem um código único, então nada entra duas vezes. Um dia que já entrou por arquivo OFX também não é gravado de novo.
- **Pagamentos agendados** no banco viram previsão de saída no fluxo de caixa. Se o agendamento for cancelado, a previsão some.

**Pagar.me, pela API**
- A cada poucos minutos o servidor busca as vendas recentes com as parcelas, os estornos e os chargebacks, e dá baixa nas parcelas já recebidas. Uma vez por dia confere o histórico completo.
- Também lê o saldo, as transferências para o banco e as tarifas. As transferências contam como movimento entre contas e as tarifas como despesa.
- **Só faz consultas** (`GET`): na antecipação, o sistema mostra o limite disponível, mas **nunca cria uma antecipação**.
- A chave da API fica só no servidor.

**Rede (maquininha)**
- **e-Rede pela API** (OAuth 2.0, somente leitura): cada pagamento com cartão é conferido pelo código da transação, com situação e valor.
- **Vendas e repasses:** hoje vêm do portal da Rede, que exige login com reCAPTCHA. Quem entra é uma pessoa, e o agente da loja só **lê** (`GET`) os dados enquanto essa sessão estiver aberta. A troca pela API da Rede está em andamento.

**Itaú**
- Hoje o extrato entra por arquivo OFX, CSV ou Excel. Cada importação fica listada e pode ser **desfeita** sem afetar o restante.
- A integração pela API do Itaú está em andamento, no mesmo modelo de somente consulta.

**Conciliação automática, com cautela**
- Cada movimento do extrato é cruzado com vendas PIX e boleto, parcelas de cartão, repasses da maquininha, despesas, comissões de arquitetos e transferências entre as contas da empresa.
- Quando um PIX, boleto ou repasse cai no banco, a venda correspondente fica marcada como **conciliada**, sem ninguém precisar conferir extrato à mão. Assim a equipe **sabe na hora que a venda feita já foi paga**.
- O sistema **só liga sozinho quando o par é único dos dois lados e há evidência forte** (nome no histórico ou data muito próxima). Nesse caso, a despesa vira paga na data em que o dinheiro saiu do banco.
- Os demais casos viram **sugestão** para uma pessoa confirmar. Uma sugestão recusada nunca é oferecida de novo.
- Os lançamentos que chegam do banco, as correções e o que as pessoas fazem na conciliação ficam na **trilha de auditoria**.

---

## Telas

### Comercial
| Orçamentos e OS | Edição da OS |
|---|---|
| ![Orçamentos e OS](docs/screenshots/02-orcamentos-os.png) | ![Edição da OS](docs/screenshots/15-os-edicao.png) |

| Clientes | Produtos (com dados fiscais) |
|---|---|
| ![Clientes](docs/screenshots/10-clientes.png) | ![Produtos](docs/screenshots/11-produtos.png) |

### Produção
![Quadro da produção](docs/screenshots/03-producao.png)

### Logística e rastreio
Cada envio anda no mapa da saída até o destino. A lista ao lado mostra onde o pacote está agora, o destino e se está no prazo ou atrasado; o gráfico mostra os envios por região.

![Mapa dos rastreios em tela cheia](docs/screenshots/17-mapa-rastreios.png)

| Rastreios com o mapa | Meta semanal de vendas |
|---|---|
| ![Rastreios](docs/screenshots/16-logistica-rastreios.png) | ![Meta semanal](docs/screenshots/18-meta-semanal.png) |

### Equipe
| Quadro de avisos | Chat da equipe |
|---|---|
| ![Quadro de avisos](docs/screenshots/19-quadro-de-avisos.png) | ![Chat da equipe](docs/screenshots/20-chat-da-equipe.png) |

### Notas fiscais
Cada OS mostra a nota de serviço e a de produto lado a lado, com o motivo em português quando algo é recusado e o que falta antes de emitir.

| Lista por OS | Detalhes da OS |
|---|---|
| ![Notas fiscais](docs/screenshots/05-notas-fiscais.png) | ![Detalhes da nota](docs/screenshots/14-nota-detalhes.png) |

### Financeiro
| Contas a pagar | Fluxo de caixa |
|---|---|
| ![Contas a pagar](docs/screenshots/07-contas-a-pagar.png) | ![Fluxo de caixa](docs/screenshots/08-fluxo-de-caixa.png) |

### Relatórios
| Relatório de vendas | DRE gerencial |
|---|---|
| ![Relatório de vendas](docs/screenshots/06-relatorio-vendas.png) | ![DRE gerencial](docs/screenshots/09-dre.png) |

### Acesso e permissões
| Login | Usuários | Perfis de acesso |
|---|---|---|
| ![Login](docs/screenshots/00-login.png) | ![Usuários](docs/screenshots/12-usuarios-permissoes.png) | ![Perfis de acesso](docs/screenshots/13-perfis-de-acesso.png) |

---

## Arquitetura

```mermaid
flowchart LR
  U[Equipe<br/>navegador / app instalado] -->|HTTPS| CF[Cloudflare Worker<br/>tela estática + proxy]
  CF -->|/api + segredo do proxy| FN[Função serverless<br/>Bun/TypeScript no Deno<br/>região São Paulo]
  FN --> DB[(PostgreSQL<br/>São Paulo)]
  CRON[Agendador do banco<br/>pg_cron] -->|segredo próprio| FN
  FN --> FOCUS[Focus NFe<br/>NF-e / NFS-e]
  FN -->|mTLS · somente leitura| BB[API Banco do Brasil<br/>extratos]
  FN -->|somente leitura| PGM[API Pagar.me]
  FN -->|somente leitura| EREDE[API e-Rede]
  FN --> ME[Melhor Envio<br/>frete, etiqueta, rastreio]
  FN -->|lista fechada de chamadas| TR[Trello<br/>quadros da equipe]
  AG[Agentes na loja<br/>impressoras HP Latex · portal Rede] -->|chave do agente| CF
  HML[Homologação<br/>outro banco, outra função] -.->|mesmo pacote, depois de aprovado| FN
```

- **Front-end:** SPA em JavaScript puro (sem framework), instalável como PWA. Gera PDF e Excel no próprio navegador e atualiza em tempo real quando outra pessoa altera algo.
- **Back-end:** TypeScript, empacotado com Bun num único arquivo e executado como função serverless perto do banco (São Paulo). O mesmo código também roda como servidor local na rede da loja.
- **Banco:** PostgreSQL, com o schema versionado no repositório. Uma cópia de segurança diária é gerada automaticamente.
- **Tarefas agendadas:** o `pg_cron` do próprio banco chama as rotinas: emissão automática de notas, sincronização bancária, conciliação e backup.
- **Agentes locais:** pequenos programas na loja leem as impressoras e o portal da adquirente e enviam os dados com uma chave própria, revogável.
- **Publicação:** um script monta e publica tudo: build, função e Worker.
- **Homologação:** toda mudança passa antes por um ambiente de teste próprio (outro banco, outra função, outro endereço), com dados de clientes trocados por fictícios. Lá o servidor só consegue chamar uma lista curta de serviços: bancos, meios de pagamento e a emissora fiscal de produção ficam bloqueados, e no Melhor Envio só dá para consultar. O pacote aprovado no teste é o mesmo que vai para a produção.

---

## Segurança

Avaliação feita com base no **OWASP Top 10**. Resumo do que está implementado:

### Autenticação e sessão
- Senhas guardadas só como hash **argon2id**. Mínimo de 8 caracteres e troca obrigatória da senha provisória no primeiro acesso.
- Sessão por token aleatório de 256 bits. No banco fica só o **hash SHA-256** do token, então um vazamento do banco não entrega sessões válidas.
- Cookie `HttpOnly` + `Secure` + `SameSite=Strict`, expiração em 12 h.
- **Bloqueio por tentativas:** 5 senhas erradas travam o login e 20 travam o endereço IP, por 10 minutos.
- Login inexistente leva o mesmo tempo que senha errada (hash "fantasma"), o que impede descobrir quais usuários existem.
- Trocar a senha ou desativar o usuário derruba as sessões em todos os aparelhos.

### Controle de acesso
- **5 perfis** (Master, Administrativo/Financeiro, Vendedora, Produção, Criação) × **áreas do sistema**, com níveis sem acesso / ver / editar e exceções por pessoa.
- Checagem **no servidor**, em toda rota da API. Rota sem regra explícita só o Master acessa (**negar por padrão**).
- **Escopo de dados:** a vendedora vê só as próprias vendas e clientes, e os valores somem para quem não tem permissão.
- Quem administra usuários não consegue liberar um nível acima do seu, nem alterar o Master. O último Master ativo não pode ser desativado.
- Ações que apagam dados em massa são exclusivas do Master.

### Dados e segredos
- **Todas as consultas SQL são parametrizadas**, sem concatenação de dados do usuário.
- Certificado digital A1 e tokens fiscais ficam **cifrados no banco com AES-256-GCM**, com a finalidade amarrada na cifra (um valor não pode ser trocado de campo). A chave existe só nos segredos do servidor, e nada disso volta para o navegador.
- Repositório com `.gitignore` em **lista fechada** (tudo é ignorado, só o código é liberado) e verificação de que não há segredos no histórico.
- A publicação da tela usa uma **lista fechada de arquivos** e é cancelada se aparecer qualquer arquivo fora dela (oculto, `.env`, banco, planilha etc.).
- **Bancos e meios de pagamento só para consulta:** o Banco do Brasil é acessado apenas pelo extrato (escopo de leitura, certificado A1 via mTLS), e o Pagar.me e a e-Rede só recebem consultas. O sistema não faz pagamentos, transferências, estornos nem antecipações.
- **Trello com trava na saída:** toda escrita passa por uma lista fechada de chamadas permitidas e só vale para um card conferido no Trello segundos antes. Card, lista e quadro nunca são apagados pelo sistema. Quem conecta a própria conta do Trello tem a autorização guardada cifrada, e ela não volta para o navegador.
- **Etiqueta de frete só com confirmação:** a compra no Melhor Envio só acontece depois que a pessoa confirma a transportadora e o valor na tela, e fica na trilha de auditoria.
- **Chat privado:** nem o Master lê conversa de que não participa; os arquivos só saem pela API, que confere a participação.
- Dados hospedados no Brasil (região São Paulo).

### Infraestrutura e cabeçalhos
- A função da API só aceita pedidos que passaram pelo Worker (segredo do proxy, comparado em tempo constante). O agendador e os avisos (webhooks) da emissora fiscal usam segredos próprios.
- **HTTPS obrigatório (HSTS)**, `Content-Security-Policy`, `X-Frame-Options`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `Permissions-Policy` (sem câmera e localização; microfone só no próprio domínio, para as mensagens de voz) e `X-Robots-Tag: noindex`.
- Arquivos ocultos (`.git`, `.env`…) bloqueados no Worker e nenhuma listagem de diretório ("Index of").
- Cabeçalhos internos da plataforma removidos das respostas, e CORS fechado (só o próprio domínio).

### Navegador
- Todo conteúdo dinâmico passa por escape de HTML antes de entrar na tela, e títulos usam `textContent`.
- Script de terceiros só roda se for exatamente o arquivo conferido (**Subresource Integrity**).
- PDFs enviados (boletos, extratos) são lidos com execução de código desativada no leitor.

### Auditoria
- Logins e tentativas recusadas ficam registrados com data e IP; **toda ação de escrita** fica registrada com o usuário e a data.

### OWASP Top 10, em resumo
| Risco | Como é tratado |
|---|---|
| A01 Controle de acesso | Perfis por área no servidor, negar por padrão, escopo por vendedora |
| A02 Falhas criptográficas | HTTPS/HSTS, argon2id, AES-256-GCM, token de sessão só em hash |
| A03 Injeção | SQL parametrizado, escape de HTML, CSP |
| A04 Design inseguro | Ações destrutivas restritas, limites de desconto e RT validados no servidor, bancos e meios de pagamento integrados só para consulta |
| A05 Configuração | Cabeçalhos de segurança, sem listagem, arquivos ocultos bloqueados, publicação por lista fechada |
| A06 Componentes vulneráveis | Auditoria de dependências, mitigação de falhas conhecidas em bibliotecas da tela |
| A07 Autenticação | Bloqueio por tentativas, sessão revogável, sem enumeração de usuários |
| A08 Integridade | SRI em script externo, segredos de webhook e de agentes |
| A09 Registro e monitoramento | Trilha de auditoria de logins e ações |
| A10 SSRF | O servidor não acessa endereços informados pelo usuário |

---

## Integrações
- **Focus NFe:** emissão de NF-e e NFS-e (padrão nacional), DANFE, XML, carta de correção, cancelamento e avisos por webhook.
- **Banco do Brasil:** extrato pela API oficial a cada 30 min, **somente leitura** (OAuth 2.0 + certificado A1 via mTLS). Detalhes em [Integração com bancos e meios de pagamento](#integração-com-bancos-e-meios-de-pagamento-somente-consulta).
- **Pagar.me:** API, **somente leitura**: vendas, parcelas, estornos, chargebacks, saldo, transferências, tarifas e limite de antecipação.
- **Rede (adquirente):** e-Rede pela API (somente leitura) para conferir cada pagamento com cartão; vendas e repasses pelo portal, migrando para a API.
- **Itaú:** extrato por arquivo, migrando para a API.
- **Impressoras HP Latex:** leitura dos trabalhos impressos (m² por OS).
- **Plataforma de vendas e rastreio:** pedidos do site e custo de frete.
- **Melhor Envio:** cotação de frete, compra de etiqueta, rastreio dos envios e romaneios (OAuth 2.0, autorização guardada cifrada).
- **Trello:** quadros da equipe ligados ao sistema nos dois sentidos, com a conta de cada pessoa ou a conta do sistema.
- **Mapas:** Leaflet com mapa do OpenStreetMap; contornos de estados do IBGE e de países do Natural Earth.
- **ViaCEP / BrasilAPI:** endereço por CEP e dados de CNPJ.

---

## Números do projeto
- ~**65 mil linhas** de código (TypeScript no servidor, JavaScript na tela, SQL)
- **Mais de 25 áreas** de tela, com perfis de acesso por área
- **10 integrações** externas
- Em produção, com uso diário pela equipe, e ambiente de homologação para testar antes

**Stack:** TypeScript · Bun · Deno (serverless) · PostgreSQL · Cloudflare Workers · JavaScript (SPA/PWA) · Leaflet · pdf.js · jsPDF · ExcelJS · Tesseract (OCR)

---

Desenvolvido por [leoaragaov](https://github.com/leoaragaov).
