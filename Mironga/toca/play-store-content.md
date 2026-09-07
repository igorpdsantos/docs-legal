# Play Console — Respostas Conteúdo do App (TOCA)

Documento com as respostas para preencher a seção **"Conteúdo do app"** (App content) no Google Play Console para o app **TOCA** (`com.mironga.toca`). As mesmas respostas valem para o **Lar Nice** (`com.mironga.larnice`) trocando o nome onde aparecer.

Acesso: Play Console → Lar Nice/TOCA → sidebar **Política e programas** → **Conteúdo do app**.

---

## 0. Detalhes principais (Store listing)

Acesso: Play Console → TOCA → sidebar **Crescimento** → **Presença na loja** → **Página principal da Play Store**.

### Nome do app

```
TOCA - Aymoré
```

> 30 caracteres máximo. O nome no celular (launcher) continua "TOCA" — esse é o nome só da listagem na Play Store.

### Descrição breve (máx. 80 chars)

```
App da Tupã Óca do Cacique Aymoré: avisos, eventos, materiais e estudo.
```

(71 chars)

### Descrição completa (máx. 4000 chars)

```
TOCA - Aymoré é a plataforma digital exclusiva da Tupã Óca do Cacique Aymoré (TOCA), criada para conectar e organizar a vida da comunidade espiritual em um só lugar.

Aqui você acompanha tudo o que acontece no terreiro:

📢 AVISOS
Mural de comunicados com confirmação de leitura, comentários, curtidas e anexos. Receba notificações dos avisos importantes do terreiro.

📅 EVENTOS
Calendário completo das giras, rituais e encontros. Confirme presença (RSVP), veja local e horário, e acompanhe as tarefas atribuídas a você.

📚 MATERIAIS
Biblioteca digital com PDFs e links de estudo organizados em pastas. Conteúdo disponível offline pra estudar a qualquer momento.

🎮 JOGOS DE APRENDIZADO
Quiz e flashcards pra aprender e revisar o conteúdo das tradições do terreiro. Progresso individual e modo multiplayer pra giras de estudo em grupo.

🔒 COMUNIDADE FECHADA
O TOCA - Aymoré é exclusivo para os membros aprovados da Tupã Óca do Cacique Aymoré. Toda nova conta passa por aprovação da administração antes de acessar o conteúdo.

🛡️ SEGURANÇA E PRIVACIDADE
• Dados criptografados em trânsito (TLS)
• Dados sensíveis (CPF/RG) criptografados em repouso (AES-256-GCM)
• Login com email/senha, Google ou Apple
• Total conformidade com a LGPD
• Você controla suas notificações e pode excluir sua conta a qualquer momento

📱 CARACTERÍSTICAS
• Funciona offline: leia avisos e materiais sem internet
• Notificações push pra não perder nada importante
• Interface limpa, com modo claro e escuro
• Em português brasileiro

O TOCA é uma plataforma desenvolvida para terreiros, centros espíritas e comunidades religiosas. Esta versão é a casa digital da Tupã Óca do Cacique Aymoré.

ATENÇÃO: este aplicativo é de uso restrito aos membros da Tupã Óca do Cacique Aymoré. Caso você não seja membro, o cadastro ficará aguardando aprovação da administração.

Suporte: i.pereira.santos.is@gmail.com
```

### Assets gráficos

| Asset | Tamanho | Status | Onde está |
|---|---|---|---|
| Ícone do app | 512×512 PNG | ✅ Pronto (usar o 1024×1024 — Play aceita) | `assets/icon.png` |
| Gráfico em destaque (feature graphic) | 1024×500 PNG | ⚠️ Falta gerar | — |
| Screenshots de celular | mín. 2, máx. 8 (1080×1920 recomendado) | ⚠️ Falta tirar | — |
| Screenshots tablet 7" | opcional | — | — |
| Screenshots tablet 10" | opcional | — | — |
| Vídeo promocional YouTube | opcional | — | — |

> **Como tirar screenshots:** rodar `MIRONGA_TENANT=toca npx expo start --dev-client` no celular Android, navegar pelas telas principais (dashboard, avisos, eventos, materiais, jogos) e tirar screenshot nativo (volume baixo + power). Recomendo no mínimo: 1 dashboard, 1 avisos, 1 evento, 1 jogos.

### Categoria

- **Categoria do app:** Estilo de vida
- **Tags:** Comunidade religiosa, Espiritualidade, Gestão de organização

### Contato

- **Email:** i.pereira.santos.is@gmail.com
- **Website (opcional):** mesma URL onde está hospedada a política
- **Telefone (opcional):** deixar em branco

---

## 1. Política de privacidade

**URL pública obrigatória.**

```
https://igorpdsantos.github.io/docs-legal/Mironga/toca/privacy-policy.html
```

**Termos de Uso** (opcional no Play Console, recomendado):

```
https://igorpdsantos.github.io/docs-legal/Mironga/toca/terms-of-use.html
```

> Hospedados via GitHub Pages no repo `igorpdsantos/docs-legal`. Pra atualizar o conteúdo, editar os HTMLs em `docs/legal/toca/` deste projeto, copiar pro repo de hospedagem e fazer push.

---

## 2. Acesso ao app (App access)

**Pergunta:** Todos ou apenas algumas partes do meu app estão restritas?

**Resposta:** `Todos ou algumas funcionalidades são restritas`

Justificativa: o app exige login (email/senha, Google ou Apple Sign-In) e novos usuários ficam com `approvalStatus: pending` até aprovação de um administrador. Sem aprovação, não há acesso ao conteúdo.

### Pré-requisito — Criar e pré-aprovar contas de revisão no Firestore

**Antes de salvar essa seção no Play Console**, criar duas contas reais no app TOCA e pré-aprová-las no Firestore. Sem isso, o revisor da Google fica preso na tela "Aguardando aprovação" e a versão é rejeitada.

**Passos:**

1. Abrir o app TOCA (build de produção) → tela de cadastro
2. Criar **Conta 1 (membro)** com email `googleplay-review-member@mironga.app` (ou outro email que você controle)
3. Criar **Conta 2 (admin)** com email `googleplay-review-admin@mironga.app`
4. Para cada conta, no Firebase Console → projeto `mironga-14be8` → Firestore:
   - `tenants/toca/users/{uid}/profile/main` → mudar `approvalStatus` de `pending` para `approved`
   - `tenants/toca/users/{uid}/profile/main` → garantir que `lgpdConsentExplicit: true` (já é gravado automaticamente no registro com email)
5. Atribuir role:
   - **Conta 1 (membro):** `tenants/toca/accessControl/userRoles/items/{uid}` → criar doc com `roleId` apontando para o role default (`medium` ou "Membro")
   - **Conta 2 (admin):** mesma estrutura, mas com `roleId` apontando para o role `administrador`. Alternativa: adicionar o email da Conta 2 em `tenants/toca/config/adminEmails`
6. Anotar as senhas em gerenciador de senhas (cofre)

### Instruções a colar no formulário do Play Console

O Play Console aceita até 5 instruções. **Recomendo 2** (membro + admin) — cobrem 100% das funcionalidades do app sem deixar o revisor perdido em opções.

---

#### **Instrução 1 — Conta de membro aprovado** ⭐ obrigatória

| Campo | Valor |
|---|---|
| **Nome** | `Conta de membro aprovado` |
| **Nome de usuário** | `googleplay-review-member@mironga.app` |
| **Senha** | (cole a senha forte que você gerou e anotou) |

**Texto do campo "Instruções":**

```
Esta é a conta de teste de um membro comum do terreiro, com acesso aos módulos principais do app.

Passos para login:
1) Abrir o app TOCA - Aymoré
2) Na tela inicial, tocar em "Já tenho conta"
3) Digitar o email e a senha fornecidos acima
4) Tocar em "Entrar"

A conta está pré-aprovada (approvalStatus = approved) e o perfil está completo, então o login leva direto pra Home sem passar pelo fluxo de aprovação ou de "Completar perfil".

Funcionalidades acessíveis com essa conta:
- Dashboard com avisos, eventos e tarefas
- Mural de avisos (curtir, comentar, marcar como lido)
- Calendário de eventos (RSVP, ver detalhes)
- Biblioteca de materiais (PDFs, links)
- Jogos de aprendizado (Quiz e Flashcards)
- Perfil do usuário (editar dados, foto, configurar notificações)
- Política de Privacidade e Termos de Uso acessíveis pelo perfil

OBSERVAÇÕES IMPORTANTES:
- O app é uma plataforma de comunidade religiosa fechada. Todo conteúdo é gerado pelos administradores do terreiro. Pra esta conta de teste, foi adicionado conteúdo de exemplo (avisos, eventos e materiais) para demonstração.
- O app funciona offline para leitura de conteúdo já visualizado.
- Notificações push exigem permissão do sistema operacional ao primeiro uso.
```

---

#### **Instrução 2 — Conta administrador** ⭐ obrigatória

| Campo | Valor |
|---|---|
| **Nome** | `Conta administrador (acesso total)` |
| **Nome de usuário** | `googleplay-review-admin@mironga.app` |
| **Senha** | (cole a senha forte que você gerou e anotou) |

**Texto do campo "Instruções":**

```
Esta é a conta de teste de administrador, com acesso total ao app incluindo as áreas de gestão.

Passos para login:
1) Abrir o app TOCA - Aymoré
2) Na tela inicial, tocar em "Já tenho conta"
3) Digitar o email e a senha fornecidos acima
4) Tocar em "Entrar"

Funcionalidades administrativas adicionais acessíveis com essa conta (além de tudo da Conta 1):
- Painel administrativo (acessível pelo menu lateral → "Administração")
- Gestão de usuários (aprovar/recusar cadastros, atribuir roles)
- Gestão de roles e permissões granulares por módulo
- Configuração do tenant (nome, vocabulário, módulos habilitados)
- Criação e edição de avisos, eventos, materiais
- Configuração de mensalidades e gestão financeira
- Visualização de extratos individuais de membros
- "Run As User" — pode visualizar o app como se fosse outro usuário (para suporte)

Acesso ao menu administrativo: deslizar da borda esquerda da tela ou tocar no ícone de menu (3 traços) no topo → escolher "Administração".
```

---

#### **Instruções 3-5 (opcionais)** — só preencher se quiser orientar testes específicos

Recomendo **NÃO** preencher essas instruções extras. Quanto mais campos, mais áreas o revisor pode explorar fora do escopo necessário, aumentando risco de falsos positivos. Se quiser usar:

- **3 — Fluxo de cadastro novo (pendente de aprovação):** pode criar uma conta nova com email do revisor e mostrar que ela fica "Aguardando aprovação" como evidência do gating documentado
- **4 — Exclusão de conta (LGPD):** orientar o revisor a testar o botão "Excluir minha conta" no perfil para validar o cumprimento da LGPD
- **5 — Login social (Google/Apple):** orientar a testar Google Sign-In ou Apple Sign-In (Apple só disponível no iOS)

---

## 3. Anúncios (Ads)

**Pergunta:** Seu app contém anúncios?

**Resposta:** `Não, meu app não contém anúncios`

Justificativa: o app não exibe banners, intersticiais, rewarded ads, native ads nem qualquer outra forma de publicidade. Não usa AdMob, IronSource, AppLovin ou similar.

---

## 4. Classificação etária (IARC)

Questionário oficial do **International Age Rating Coalition**. As respostas abaixo levam a classificação **Livre (L) — Geral / 3+**.

| Categoria | Pergunta resumida | Resposta |
|---|---|---|
| **Violência** | Existe violência (real, animada, fantasia)? | **Não** |
| **Sangue ou sangue e gore** | Tem representação de sangue? | **Não** |
| **Conteúdo sexual** | Tem nudez, conteúdo sexual ou sugestivo? | **Não** |
| **Linguagem imprópria** | Tem palavrões ou linguagem grosseira? | **Não** |
| **Apostas e jogos de azar** | Permite ou simula apostas, dinheiro real? | **Não** (módulo financeiro registra mensalidades/estoque, não joga) |
| **Compras dentro do app** | Tem in-app purchases / IAP? | **Não** |
| **Conteúdo digital comprável** | Vende moedas/loot boxes/itens digitais? | **Não** |
| **Drogas, álcool, tabaco** | Faz referência ou mostra consumo? | **Não** |
| **Crime real** | Faz referência a crimes reais? | **Não** |
| **Discriminação e ódio** | Promove discriminação ou ódio? | **Não** |
| **Religião** | Tem temática religiosa? | **Sim** (Umbanda, Espiritismo e tradições religiosas brasileiras — religião lícita reconhecida) |
| **Política** | Tem temática política partidária? | **Não** |
| **Localização do usuário** | Compartilha localização com outros usuários? | **Não** (não usamos GPS nem partilha de localização) |
| **Conteúdo gerado por usuários** | Permite que usuários publiquem conteúdo visível a outros? | **Sim** (módulo Avisos — posts, comentários, imagens — apenas visíveis dentro da comunidade fechada; moderação por admins do terreiro) |
| **Compartilhamento de informações pessoais** | Permite compartilhamento livre de PII com estranhos? | **Não** (comunidade fechada, requer aprovação) |
| **Comunicação entre usuários** | Permite chat/mensagens entre usuários? | **Sim, limitado** (comentários em avisos — não há DM/chat direto) |

> **Atenção sobre a categoria Religião:** o questionário IARC pergunta sobre conteúdo religioso para garantir que não há proselitismo violento, ataque a outras religiões ou apologia a sectas. Conteúdo educativo e prático de tradições religiosas legais (Umbanda, Espiritismo) é classificado como **Livre**. Se o questionário tiver subcampos sobre "violência ritual" ou "sacrifício", responda **Não** — o aplicativo trata apenas de aspectos culturais, educativos e organizacionais.

**Resultado esperado:** Livre / Geral / 3+ (todas as faixas etárias).

---

## 5. Público-alvo e conteúdo (Target audience and content)

**Pergunta 1: A qual público-alvo seu app se destina?**

Marcar **somente**:
- ☑️ **18 anos ou mais**

Justificativa: o app gerencia uma comunidade religiosa/espiritual com cobrança de mensalidades, gestão financeira e dados sensíveis (CPF, RG). É dirigido a membros adultos do terreiro/centro. Embora seja seguro para todas as idades em conteúdo, o público-alvo prático são adultos responsáveis pela vida administrativa da comunidade.

**Pergunta 2: O app é projetado especificamente para crianças?**

**Resposta:** `Não`

**Pergunta 3: O app contém conteúdo que possa atrair crianças?**

**Resposta:** `Não`

Justificativa: interface utilitária/administrativa, sem mascotes, personagens cartoon, gamificação infantil ou elementos visuais voltados a crianças. Os jogos educativos (Quiz/Flashcards) têm visual adulto e temática religiosa/espiritual.

**Pergunta 4: Avisos / declarações**

Marcar:
- ☑️ Declaração de que o app **não** se destina a crianças e **não** está sujeito ao COPPA (US) nem ao GDPR Kids (EU)

---

## 6. Apps e jogos para a família (Designed for Families)

**Não se inscrever neste programa.** O TOCA não é direcionado a crianças.

---

## 7. Notícias

**Pergunta:** Seu app é um app de notícias?

**Resposta:** `Não`

---

## 8. COVID-19 / Contact Tracing

**Resposta:** `Não, o app não rastreia contatos nem fornece informações relacionadas a COVID-19`

---

## 8.1 Declaração de saúde (Health declaration)

Acesso: Play Console → Conteúdo do app → **Declaração de saúde**.

**Pergunta:** Seu app é um aplicativo de saúde ou bem-estar?

**Resposta:** `Não`

Justificativa: o TOCA - Aymoré é uma plataforma de gestão de comunidade religiosa/espiritual. Não oferece serviços médicos, não fornece diagnósticos, não rastreia indicadores de saúde, não conecta com profissionais de saúde, não tem conteúdo médico. Os módulos do app são: comunicação interna (avisos), eventos, materiais de estudo religioso, jogos de aprendizado de tradições religiosas, e gestão administrativa (mensalidades, estoque) — nada disso se enquadra na categoria "saúde".

Se a Play Console pedir mais detalhes, marcar:
- ☐ Não rastreia sintomas, condições ou tratamentos médicos
- ☐ Não oferece consultas médicas ou telemedicina
- ☐ Não oferece informações sobre medicamentos
- ☐ Não rastreia exercícios físicos, sono ou nutrição

---

## 9. Dados confidenciais e ações dispositivas

**Pergunta:** Seu app acessa SMS, ligações, ou requer acesso a dados sensíveis do Android?

**Resposta:** `Não`

Justificativa: o app pede permissões padrão (notificações, câmera para foto de perfil, galeria para upload de imagens) — nenhuma das permissões `SMS_*`, `CALL_*` ou de dados confidenciais.

---

## 9.1 Declaração de permissões — Fotos e vídeos

Acesso: Play Console → Conteúdo do app → **Permissões confidenciais e ações dispositivas** → seção **Fotos e vídeos**.

**Pergunta:** Por que seu app precisa de acesso a fotos e vídeos do usuário?

**Resposta a colar:**

```
O TOCA - Aymoré solicita acesso à galeria de fotos e à câmera apenas quando o usuário toca explicitamente em ações como "Selecionar foto", "Tirar foto" ou "Adicionar imagem". O acesso é usado para quatro finalidades, todas iniciadas pelo próprio usuário:

1) Foto de perfil — usuário escolhe foto da galeria ou tira foto com a câmera para o próprio perfil.
2) Anexos em avisos — administradores e membros com permissão podem anexar imagens ao publicar avisos no mural da comunidade.
3) Imagens em materiais de estudo — administradores podem anexar imagens em itens da biblioteca de materiais.
4) Fotos de produtos do estoque — administradores podem fotografar produtos do estoque interno para identificação.

Nenhuma foto é acessada sem ação direta do usuário. As imagens são armazenadas no Firebase Storage do projeto, criptografadas em trânsito via HTTPS/TLS.
```

**Funcionalidade principal selecionada:** `Outros` (ou "App-creator content" / "Conteúdo criado no app" se disponível)

> Se a Play Console pedir vídeo demonstrativo do uso da permissão: gravar tela do celular mostrando o fluxo de "Editar perfil → Selecionar foto → Galeria". 30 segundos é suficiente.

---

## 9.2 Apps governamentais

Acesso: Play Console → Conteúdo do app → **Apps governamentais**.

**Pergunta:** Seu app é desenvolvido por (ou em nome de) uma entidade governamental?

**Resposta:** `Não`

Justificativa: o TOCA - Aymoré é um aplicativo desenvolvido por um desenvolvedor independente para gestão de uma comunidade religiosa privada (terreiro). Não está associado a nenhuma entidade governamental federal, estadual ou municipal, e não presta serviços públicos.

---

## 10. Segurança de dados (Data safety)

Seção mais detalhada. Resumo das respostas:

**Coleta de dados?** `Sim`

**Compartilha dados com terceiros?** `Não` (Firebase é o provedor de infra; Google considera "processador", não "compartilhamento")

**Os dados são criptografados em trânsito?** `Sim` (HTTPS/TLS via Firebase)

**Usuários podem solicitar a exclusão dos dados?** `Sim` (botão "Excluir minha conta" no perfil)

### Tipos de dados coletados (marque os que se aplicam):

**Informações pessoais:**
- ☑️ Nome — obrigatório, conta de usuário, criptografado em trânsito, usuário pode excluir
- ☑️ Endereço de email — obrigatório, conta de usuário, criptografado em trânsito, usuário pode excluir
- ☑️ Número de telefone — opcional, conta de usuário, criptografado em trânsito, usuário pode excluir
- ☑️ Endereço — opcional, conta de usuário, criptografado em trânsito, usuário pode excluir
- ☑️ Documento (CPF/RG) — opcional, identificação no terreiro, criptografado em trânsito **e em repouso (AES-256-GCM)**, usuário pode excluir

**Fotos e vídeos:**
- ☑️ Fotos — opcional (foto de perfil, upload em avisos), conta de usuário e funcionalidades do app, criptografado em trânsito, usuário pode excluir

**Arquivos e documentos:**
- ☑️ Arquivos — funcionalidade do app (uploads de PDF nos materiais e avisos), criptografado em trânsito

**Atividade no app:**
- ☑️ Interações no app — funcionalidades do app (progresso nos jogos, RSVPs, comentários), criptografado em trânsito

**Identificadores de dispositivo ou de outras coisas:**
- ☑️ ID de instalação único — funcionalidades do app (token de push), criptografado em trânsito, usuário pode excluir

**Não marcar:**
- ❌ Localização (não coletamos GPS)
- ❌ Histórico de pesquisa na web
- ❌ Histórico de instalação de outros apps
- ❌ Dados financeiros bancários (mensalidades são registradas como info, não como pagamento processado pelo app)
- ❌ Áudio gravado pelo usuário
- ❌ Saúde e condicionamento físico

---

## Checklist final antes de publicar em PRODUÇÃO

**Crescimento → Presença na loja → Página principal da Play Store:**

- [ ] Nome do app: `TOCA - Aymoré`
- [ ] Descrição breve (~70-80 chars) preenchida
- [ ] Descrição completa preenchida
- [ ] Ícone 512×512 (`assets/icon.png` aceita)
- [ ] Gráfico em destaque 1024×500 (feature graphic)
- [ ] Mínimo 2 screenshots de celular (1080×1920 recomendado)
- [ ] Categoria selecionada: Estilo de vida
- [ ] Email de contato preenchido

**Política e programas → Conteúdo do app:**

- [ ] Política de Privacidade hospedada em URL pública e linkada
- [ ] Termos de Uso hospedados (opcional, mas recomendado)
- [ ] Conta de teste criada e pré-aprovada no Firestore
- [ ] Credenciais de teste informadas em "Acesso ao app"
- [ ] Anúncios: Não
- [ ] Classificação etária: questionário respondido → Livre (L)
- [ ] Público-alvo: 18+
- [ ] App para família: Não se inscreveu
- [ ] Notícias: Não
- [ ] **Declaração de saúde: Não (seção 8.1)**
- [ ] **Permissões — Fotos e vídeos declaradas (seção 9.1)**
- [ ] Segurança de dados: questionário completo

**Versão em Produção:**

- [ ] AAB de produção uploadado (`eas submit --platform android --profile production`)
- [ ] Notas de versão preenchidas (em pt-BR e idiomas adicionais se aplicável)
- [ ] Revisar e enviar para análise

---

## Notas de adaptação para outros tenants

Para reusar este documento em outro tenant (Lar Nice, etc.):

1. **Substituir nomes:** "TOCA" → "Lar Nice"; "terreiro" → "centro" (ou outro `contextName` do tenant)
2. **Substituir bundle ID:** `com.mironga.toca` → `com.mironga.larnice`
3. **Substituir URL da política de privacidade** (cada tenant deve ter sua própria URL pública)
4. **Religião:** se o tenant não for de tradição afro-brasileira, ajustar a categoria do IARC (ainda assim respondendo "Sim" para religião — Espiritismo, católica, etc., todas levam a Livre)
5. **Compartilhamento de info:** se o tenant ativar funcionalidades como "lista pública de membros" ou similar, revisar a seção 10 (Segurança de dados)
