# Casa Automática — Roadmap de implementação do MVP

> Status: **validado pelo operador em 12/09/2026**. Registrado pelo condutor na mesma data.
> Alterado pelo operador em 15/09/2026: M1 · Banco volta a ter dois projetos Supabase, `dev` e `prod`, com a casa de teste só no `dev`. M1 · CI ganhou checagem de tipos na CI, git hook local e proteção da `main`, para que a verificação não dependa do relato de nenhuma ferramenta de IA.
> Alterado pelo operador em 20/09/2026: a seção 3.5 do `scope-brief.md` fixou os requisitos de segurança. M1 · Banco ganhou Row Level Security, M2 ganhou sessão por cookie, CSRF e rate limit, e M1 · CI ganhou os cabeçalhos HTTP de segurança e a auditoria de dependências vulneráveis.
> Alterado pelo operador de produto em 04/12/2026: nasce a Etapa local, que antecipa um recorte da API e do frontend para rodar em `localhost`. O M2 deixa de depender de M1 · CI. A `M1.6-deploy-na-casa` passa a depender do M2 inteiro.
> Base: [../scope-brief.md](../scope-brief.md) v2, aprovado em 11/09/2026. A validação do scraping da SEFAZ-SP com nota real foi concluída em 12/09/2026.
> Unidade de planejamento: **marco (M)**, não data. O time trabalha nas horas vagas, então cada marco tem entregáveis verificáveis e um critério de pronto, e nada de prazo fixo. A ordem é obrigatória; marcos com o mesmo número podem andar em paralelo.

## Como ler

- **Entrega:** o que existe no repositório ao fim do marco.
- **Pronto quando:** critério objetivo, verificável por qualquer pessoa do time. O DoD geral (próximo artefato) vale por cima de todos.
- **Depende de:** marcos que precisam estar prontos antes.

---

## Etapa local — o mínimo da casa em `localhost`

Decidida pelo operador de produto em 04/12/2026. Ela vem antes do resto das Etapas 1 a 3.

**Objetivo:** o caixa paga o aluguel e as contas variáveis, e a parte de cada morador aparece no saldo. Uma nota de mercado vira despesa dividida. Tudo roda em `localhost`, contra o `dev`.

**Regras da etapa:**
- A API escuta só em `127.0.0.1`. Nada desta etapa vai para o servidor nem para a internet.
- Sob essa condição, ficam para depois a validação do JWT do Supabase Auth, a sessão por cookie, o CSRF, o rate limit e o login no web.
- A API resolve a casa pela configuração. O morador que age vem de uma escolha na tela. Esse ponto mora num único middleware, que o resto do M2 troca pela autenticação.
- O item H2 do DoD geral é cumprido pela exceção que ele mesmo prevê: o contrato de cada rota escreve o motivo.
- Não ficam para depois: dinheiro em centavos, rateio pelo maior resto, ledger imutável, RLS e auditoria por casa, migrações versionadas, teste da NFC-e contra HTML gravado, e o resto do DoD geral.
- Cada unidade da etapa é um recorte de um marco existente, com o id do marco, como `M2.1` ou `M4.1`. O resto do marco vem depois, em unidades próprias.
- Na etapa, a ordem entre os recortes é a fila de `docs/fase 1/estado.md`. As dependências entre M2 e M10 voltam a valer para o resto de cada marco.

| Recorte | Marco | Entrega | Fica para depois |
|---|---|---|---|
| casa e auditoria | M1 · Banco | `M1.3-house-e-auditoria`, como aprovada | nada |
| API local | M2 | Fastify e Zod, `GET /health`, erro padronizado, OpenAPI gerado, conexão como `api_app` com a casa por transação, morador escolhido sem autenticação | JWT, cookie, CSRF, rate limit |
| pessoas | M3 | `person`, `residency` com vigência, só morador ativo escreve | etiquetas, `user_profile`, convite |
| ledger | M4 | o M4 inteiro, com a conta Caixa da Casa | nada |
| despesas e contas da casa | M5 · Despesas | despesa com divisão igual, por percentual e por item, maior resto, depósito no caixa, conta fixa como modelo, conta variável paga pelo caixa | acerto, QR Pix, ranking, sugestão, fechamento |
| NFC-e | M6 | o M6 inteiro, com a URL do QR colada à mão | nada |
| web local | M8, M9 e M10 | React e Vite, textos na pasta de i18n, escolha do morador, telas de pessoas, despesa, saldos, contas da casa e revisão da nota | PWA, login, câmera, calendário, cliente gerado |

M5 · Calendário e M7 não têm recorte na etapa.

**Pronto quando:** um mês de aluguel e uma conta variável são lançados pelo caixa no `dev`, e o saldo de cada morador mostra a parte certa; uma nota real de mercado, colada como URL, vira despesa dividida; o `README.md` diz como subir API e web em `localhost` contra o `dev`.

**Depende de:** M0 e M1 · Banco. Não depende de M1 · CI.

---

## Etapa 1 — Infraestrutura

### M0 · Fundação do repositório
**Entrega:** monorepo pnpm com `apps/api`, `apps/web`, `packages/shared`; TypeScript, ESLint e Prettier compartilhados; `README.md` com "como rodar em 5 minutos"; `.env.example` por app; `docs/` com brief, roadmap, DoD e, depois, OpenAPI.
**Pronto quando:** `pnpm install && pnpm -r build` passa numa máquina limpa; lint passa; um teste de fumaça por app roda e passa.
**Depende de:** nada.

### M1 · Banco e ambientes
**Entrega:** dois projetos Supabase, `dev` e `prod`, em organizações gratuitas separadas e documentados, com Data API desligada em ambos; migrações versionadas com Drizzle em `apps/api/drizzle`; comando único para aplicar migrações em qualquer ambiente; Supabase local via CLI documentado como opcional; primeira migração criando `house` e a tabela de auditoria com seu trigger; Row Level Security por `house` nas tabelas centrais, como o `docs/scope-brief.md`, seção 3.5, exige.
**Pronto quando:** a migração inicial passa num Postgres local, depois aplica em `dev` e em `prod` sem intervenção manual, com o `prod` exportado antes; a casa de teste existe no `dev` e a casa real existe no `prod`; uma alteração de teste numa tabela auditada gera linha na auditoria; consulta direta ao Postgres com outra `house` não retorna linha, mesmo sem filtro na query.
**Depende de:** M0.

### M1 · Pipeline de CI e deploy
**Entrega:** GitHub Actions rodando lint, checagem de tipos, testes e build a cada push e PR; git hook local que roda lint e checagem de tipos antes do commit; proteção da `main` que só aceita código com a CI verde; workflow de deploy por SSH para o servidor, disparado em push na `main`; `docker-compose.yml` com API, build estático do web e Caddy; Cloudflare Tunnel documentado; segredos do repositório listados no README (nomes, não valores); cabeçalhos HTTP de segurança no Caddy e auditoria de dependências vulneráveis na CI, como o `docs/scope-brief.md`, seção 3.5, exige; containers sem privilégio de `root` e instalação de dependências sem execução de script de pacote.
**Pronto quando:** um push na `main` com uma alteração trivial chega ao domínio da casa sem ninguém tocar no servidor; PR com teste quebrado fica vermelho e não entra na `main`; commit com erro de lint ou de tipo é barrado na máquina de quem commitou; a resposta do Caddy traz os cabeçalhos de segurança, no web estático e no proxy da API; uma dependência com vulnerabilidade conhecida publicada deixa a CI vermelha; o usuário efetivo dentro de cada container não é `root`.
**Depende de:** M0. Pode andar em paralelo com M1 · Banco.

---

## Etapa 2 — API

### M2 · Esqueleto da API e autenticação
**Entrega:** Fastify + Zod com geração de OpenAPI em `docs/openapi.json` a partir dos schemas; validação do JWT do Supabase Auth em todas as rotas; middleware que resolve usuário → `person` → morador ativo da `house`; rota `GET /health`; erro padronizado; módulo `people` vazio como modelo de estrutura de módulo; sessão amarrada a cookie, proteção contra CSRF e rate limit na API, como o
`docs/scope-brief.md`, seção 3.5, exige.
**Pronto quando:** uma requisição sem token recebe 401, com token válido de morador ativo recebe 200 em `/health`; OpenAPI gerado valida num linter; teste de integração sobe a API contra o Postgres local; remover o cookie de sessão do navegador desloga, sem outro estado de login sobrevivendo; requisição repetida além do limite recebe 429; requisição que muda estado sem prova de origem própria recebe 403.
**Depende de:** M1 · Banco. Alterado em 04/12/2026: antes dependia também de M1 · CI. Expor a API exige o M2 inteiro, pela `M1.6-deploy-na-casa`.

### M3 · Módulo Pessoas
**Entrega:** schema `person`, `person_tag` (visitante, prestador, parente), `residency` (morador com vigência), `user_profile` (ligação Supabase Auth ↔ person); CRUD de pessoas; entrada e saída de morador; fluxo de convite: morador ativo cria `person` e gera convite; quem aceita vira `user_profile`; regra "só morador ativo edita" aplicada centralmente.
**Pronto quando:** teste cobre: morador que saiu perde escrita e mantém histórico; pessoa sem usuário existe e é usável em despesas; convite aceito loga e edita; convite de não-morador é rejeitado.
**Depende de:** M2.

### M4 · Ledger e plano de contas
**Entrega:** `account` (uma por person + Caixa da Casa), `ledger_entry` imutável (sem UPDATE/DELETE por permissão de banco), `cost_center` em árvore; função de saldo por conta; teste de propriedade: soma de todas as contas é sempre zero.
**Pronto quando:** tentativa de alterar ou apagar lançamento falha no banco; saldo de qualquer conta é a soma das linhas e bate com o teste de propriedade em 1.000 lançamentos aleatórios; árvore de centros de custo aceita profundidade arbitrária e recusa ciclo.
**Depende de:** M3.

### M5 · Despesas, divisão e acertos
**Entrega:** `expense` com participantes e forma de divisão por lançamento (igual, por percentual, por item); geração das linhas de ledger a partir da despesa; arredondamento determinístico por maior resto; `settlement` (acerto) com status, confirmado por, confirmado em, meio (`manual`); geração de payload de QR Pix estático (BR Code) por parte; ranking por saldo; sugestão de próximo pagador; fechamento de período configurável por casa (mensal ou manual) que gera extrato e marca o período.
**Pronto quando:** para qualquer despesa, soma das partes é igual ao valor em centavos; mesma despesa gera sempre o mesmo rateio; QR gerado é lido por app bancário e mostra valor certo; fechamento não altera nenhum lançamento anterior; ranking e sugestão têm teste com cenário de três moradores e um convidado.
**Depende de:** M4.

### M5 · Calendário básico
**Entrega:** `event` com RRULE (biblioteca iCalendar), participantes e módulo de origem; eventos automáticos de vencimento e fechamento (financeiro) e de vigência de visita (pessoas); CRUD de eventos manuais; expansão de recorrência num intervalo; feed ICS autenticado por token por usuário.
**Pronto quando:** feed ICS importa no Google Calendar e no iPhone com recorrência correta; criar despesa com vencimento cria evento; teste de expansão de RRULE cobre diário, semanal, mensal por dia do mês.
**Depende de:** M3. Pode andar em paralelo com M5 · Despesas.

### M6 · NFC-e (São Paulo)
**Pré-requisito confirmado pelo operador em 2026-09-12:** validado com nota real que a URL do QR abre sem captcha e com itens. Script de validação já existe; URL de uma nota: https://www.nfce.fazenda.sp.gov.br/NFCeConsultaPublica/Paginas/ConsultaQRCode.aspx?p=35260942591651268030650730000510021158014173%7C3%7C1. 
**Entrega:** `invoice_raw` imutável (URL, chave, HTML bruto, data de captura); decodificação da chave (UF, período, CNPJ, número); adaptador `sefaz-sp` isolado atrás de uma interface por UF; despesa gerada em rascunho com itens editáveis (remover, adicionar personalizado, participantes por item); caminho manual sempre disponível.
**Pronto quando:** teste do adaptador roda contra HTML gravado, não contra o portal; nota real de mercado gera rascunho com todos os itens e total igual ao da nota; falha do portal degrada para manual com mensagem clara, sem erro 500.
**Depende de:** M5 · Despesas.

### M7 · Contrato fechado
**Entrega:** OpenAPI final gerado e commitado; cliente TypeScript gerado em `packages/shared`; testes de contrato garantindo que o OpenAPI commitado é igual ao gerado.
**Pronto quando:** CI falha se alguém muda uma rota sem atualizar o OpenAPI commitado.
**Depende de:** M3, M5 (ambos), M6.

---

## Etapa 3 — Frontend

### M8 · Base do PWA
**Entrega:** React + Vite como PWA (manifest, service worker, ícone); login via Supabase Auth com sessão persistente e logout por inatividade; pasta de i18n com pt-BR; layout mobile-first com navegação entre módulos; cliente gerado do OpenAPI; página de erro e estado offline mínimo.
**Pronto quando:** instala na tela inicial de Android e iPhone; fecha e reabre logado; fica inativo pelo tempo configurado e desloga; Lighthouse marca como PWA instalável.
**Depende de:** M7.

### M9 · Telas de Pessoas
**Entrega:** lista e cadastro de pessoas com etiquetas; entrada e saída de morador; convite e aceite.
**Pronto quando:** os três moradores estão cadastrados e logados na casa real, no `prod`; um visitante de teste existe sem login.
**Depende de:** M8.

### M9 · Telas de Financeiro
**Entrega:** lançar despesa com divisão por lançamento; lista e detalhe; saldos, ranking e sugestão de próximo pagador; acertos com QR Pix e confirmação manual; fechamento e extrato; gestão da árvore de centros de custo.
**Pronto quando:** um mês real de despesas dos moradores é lançado e fechado na casa real, no `prod`, sem workaround; QR Pix pago de verdade por um morador e confirmado manualmente.
**Depende de:** M8. Pode andar em paralelo com M9 · Pessoas.

### M10 · Calendário e NFC-e no app
**Entrega:** vista de mês e semana; criação de evento manual; link para assinar o feed ICS; leitura de QR pela câmera; revisão do rascunho da nota com edição de itens e participantes por item.
**Pronto quando:** compra real de mercado vai do QR à despesa rateada em menos de dois minutos no celular; feed assinado no calendário do celular de cada morador.
**Depende de:** M9 (ambos).

### M11 · Corte do MVP
**Entrega:** uso real pelos três moradores por um ciclo de fechamento completo; lista de bugs triada; documentação de operação (backup do Supabase, reativação de projeto pausado, redeploy manual).
**Pronto quando:** um fechamento mensal inteiro aconteceu só pelo app, e o time decide por escrito que a Fase 2 pode começar.
**Depende de:** M10.

---

## Riscos conhecidos e onde estão tratados

| Risco | Marco | Mitigação |
|---|---|---|
| Portal SEFAZ-SP com captcha ou mudança de layout | M6 | Validação prévia; adaptador isolado; testes contra HTML gravado; manual como padrão |
| Projeto Supabase `dev` pausar por inatividade | M1 | Documentado; reativação é um clique; migrações reaplicáveis. O `prod` fica ativo pelo uso diário da casa |
| Migração errada atingir o dado real no `prod` | M1 · Banco | Migração passa antes num Postgres local e no `dev`; exportação do `prod` antes de cada migração |
| Ferramenta de IA ler ou escrever dado real | M1 · Banco | MCP do Supabase só no `dev`, somente leitura, pela regra 06 |
| Servidor fraco e compartilhado com outros serviços da casa | M1 · CI | Compose enxuto, sem serviço além de API, web estático e Caddy. Limite de memória no guest do Proxmox |
| Rateio com centavos errados | M5 | Teste de propriedade: soma das partes = total, sempre |
| Rota nova sem contrato atualizado | M7 | CI compara OpenAPI gerado com o commitado |
| Perda de credencial SSH de deploy | M1 · CI | Chave dedicada só para deploy, listada no README, revogável |

## Fora deste roadmap

Fases 2 a 4, webhook de pagamento, outros estados de NFC-e, apps nas lojas via Capacitor. Cada um entra como roadmap próprio quando o MVP for cortado.
