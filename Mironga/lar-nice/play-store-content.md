# Play Console — Respostas Conteúdo do App (Lar Nice)

Documento com as respostas para preencher a seção **"Conteúdo do app"** (App content) no Google Play Console para o app **Lar Nice** (`com.mironga.larnice`) — a casa digital do **CEAE Manchester Nice — Centro Espírita**.

Acesso: Play Console → Lar Nice → sidebar **Política e programas** → **Conteúdo do app**.

> Baseado no documento equivalente do TOCA (que passou pela revisão da Google). As respostas de política/segurança são as mesmas — só muda o nome, o bundle, a tradição (Espiritismo) e as URLs.

---

## 0. Detalhes principais (Store listing)

Acesso: Play Console → Lar Nice → sidebar **Crescimento** → **Presença na loja** → **Página principal da Play Store**.

> ⚙️ Os campos abaixo (nome, descrição breve, descrição completa, ícone e feature graphic) já foram **publicados via API** por este processo. Confira/edite direto no painel se quiser ajustar o texto. **Faltam as screenshots** (obrigatórias só pra produção — não pra teste interno).

### Nome do app

```
Lar Nice
```

> 30 caracteres máximo.

### Descrição breve (máx. 80 chars)

```
App do Lar Nice: avisos, eventos, materiais e estudo da doutrina espírita.
```

### Descrição completa (máx. 4000 chars)

```
Lar Nice é a plataforma digital do CEAE Manchester Nice — Centro Espírita, criada para conectar e organizar a vida da comunidade em um só lugar.

Aqui você acompanha tudo o que acontece no centro:

📢 AVISOS
Mural de comunicados com confirmação de leitura, comentários, curtidas e anexos. Receba notificações dos avisos importantes do centro.

📅 EVENTOS
Calendário completo de reuniões, palestras, estudos e encontros. Confirme presença (RSVP), veja local e horário, e acompanhe as tarefas atribuídas a você.

📚 MATERIAIS
Biblioteca digital com PDFs e links de estudo organizados em pastas. Conteúdo disponível offline pra estudar a qualquer momento.

🎮 JOGOS DE APRENDIZADO
Quiz e flashcards pra aprender e revisar o conteúdo da doutrina espírita. Progresso individual e modo em grupo para encontros de estudo.

💠 GESTÃO DO CENTRO
Controle de mensalidades, estoque e finanças da casa, com transparência e histórico.

🔒 COMUNIDADE FECHADA
O Lar Nice é exclusivo para os frequentadores aprovados do CEAE Manchester Nice. Toda nova conta passa por aprovação da administração antes de acessar o conteúdo.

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

O Lar Nice é a casa digital do CEAE Manchester Nice — Centro Espírita.

ATENÇÃO: este aplicativo é de uso restrito aos frequentadores do CEAE Manchester Nice. Caso você não seja membro, o cadastro ficará aguardando aprovação da administração.

Suporte: i.pereira.santos.is@gmail.com
```

### Assets gráficos

| Asset | Tamanho | Status | Onde está |
|---|---|---|---|
| Ícone do app | 512×512 PNG | ✅ Publicado via API | `assets/lar-nice/icon.png` (1024) redimensionado |
| Gráfico em destaque (feature graphic) | 1024×500 PNG | ✅ Publicado via API | gerado por `scripts/generate_larnice_store_assets.py` |
| Screenshots de celular | mín. 2, máx. 8 (1080×1920 recomendado) | ⚠️ Falta tirar (só pra produção) | — |
| Screenshots tablet 7"/10" | opcional | — | — |
| Vídeo promocional YouTube | opcional | — | — |

> **Como tirar screenshots:** rodar `MIRONGA_TENANT=lar-nice npx expo start --dev-client` (ou instalar o build de teste) num celular Android, navegar pelas telas principais (dashboard, avisos, eventos, materiais, jogos) e tirar screenshot nativo. Mínimo recomendado: 1 dashboard, 1 avisos, 1 evento, 1 jogos.

### Categoria

- **Categoria do app:** Estilo de vida
- **Tags:** Comunidade religiosa, Espiritualidade, Gestão de organização

### Contato

- **Email:** i.pereira.santos.is@gmail.com
- **Website (opcional):** https://igorpdsantos.github.io/docs-legal/Mironga/lar-nice/
- **Telefone (opcional):** deixar em branco

---

## 1. Política de privacidade

**URL pública obrigatória.**

```
https://igorpdsantos.github.io/docs-legal/Mironga/lar-nice/privacy-policy.html
```

**Termos de Uso** (opcional no Play Console, recomendado):

```
https://igorpdsantos.github.io/docs-legal/Mironga/lar-nice/terms-of-use.html
```

**Exclusão de conta** (Segurança de dados → Exclusão de dados do usuário):

```
https://igorpdsantos.github.io/docs-legal/Mironga/lar-nice/account-deletion.html
```

> Hospedados via GitHub Pages no repo `igorpdsantos/docs-legal`, pasta `Mironga/lar-nice/`. Pra atualizar, editar os HTMLs em `docs/legal/lar-nice/` deste projeto, copiar pro repo de hospedagem e fazer push.

---

## 2. Acesso ao app (App access)

**Pergunta:** Todos ou apenas algumas partes do meu app estão restritas?

**Resposta:** `Todos ou algumas funcionalidades são restritas`

Justificativa: o app exige login (email/senha, Google ou Apple Sign-In) e novos usuários ficam com `approvalStatus: pending` até aprovação de um administrador. Sem aprovação, não há acesso ao conteúdo.

### Pré-requisito — Criar e pré-aprovar contas de revisão no Firestore

**Antes de salvar essa seção no Play Console**, criar duas contas reais no app Lar Nice e pré-aprová-las no Firestore. Sem isso, o revisor da Google fica preso na tela "Aguardando aprovação" e a versão é rejeitada.

**Passos:**

1. Abrir o app Lar Nice (build de produção) → tela de cadastro
2. Criar **Conta 1 (membro)** com email `googleplay-review-member@mironga.app` (ou outro email que você controle)
3. Criar **Conta 2 (admin)** com email `googleplay-review-admin@mironga.app`
4. Para cada conta, no Firebase Console → projeto `mironga-14be8` → Firestore:
   - `tenants/lar-nice/users/{uid}/profile/main` → mudar `approvalStatus` de `pending` para `approved`
   - `tenants/lar-nice/users/{uid}/profile/main` → garantir que `lgpdConsentExplicit: true` (já é gravado automaticamente no registro com email)
5. Atribuir role:
   - **Conta 1 (membro):** `tenants/lar-nice/accessControl/userRoles/items/{uid}` → criar doc com `roleId` apontando para o role default (`medium` ou "Membro")
   - **Conta 2 (admin):** mesma estrutura com `roleId` do role `administrador`. Alternativa: adicionar o email da Conta 2 em `tenants/lar-nice/config/adminEmails`
6. Anotar as senhas em gerenciador de senhas (cofre)

### Instruções a colar no formulário do Play Console

O Play Console aceita até 5 instruções. **Recomendo 2** (membro + admin).

---

#### **Instrução 1 — Conta de membro aprovado** ⭐ obrigatória

| Campo | Valor |
|---|---|
| **Nome** | `Conta de membro aprovado` |
| **Nome de usuário** | `googleplay-review-member@mironga.app` |
| **Senha** | (cole a senha forte que você gerou e anotou) |

**Texto do campo "Instruções" (≤500 chars — este tem 445):**

```
Conta de membro aprovado, perfil completo. Login: abra o app Lar Nice, toque em "Já tenho conta", informe o email e a senha acima e toque em "Entrar" — vai direto para a Home. Acessa: mural de avisos, eventos com RSVP, materiais (PDF/links) e jogos (quiz/flashcards). App de comunidade fechada: a conta já está pré-aprovada, então não passa pela tela de aprovação nem de completar perfil. Notificações pedem permissão do sistema no 1º uso.
```

---

#### **Instrução 2 — Conta administrador** ⭐ obrigatória

| Campo | Valor |
|---|---|
| **Nome** | `Conta administrador (acesso total)` |
| **Nome de usuário** | `googleplay-review-admin@mironga.app` |
| **Senha** | (cole a senha forte que você gerou e anotou) |

**Texto do campo "Instruções" (≤500 chars — este tem 455):**

```
Conta de administrador, acesso total. Login: abra o app Lar Nice, toque em "Já tenho conta", informe o email e a senha acima e toque em "Entrar". Além de tudo da conta de membro, acessa o Painel Administrativo (menu lateral → "Administração"): gestão de usuários e funções, configuração do centro e módulos, criação de avisos/eventos/materiais, mensalidades e finanças. Abrir o menu: deslize da borda esquerda ou toque no ícone de menu (3 traços) no topo.
```

---

#### **Instruções 3-5 (opcionais)**

Recomendo **NÃO** preencher — quanto mais campos, mais áreas fora do escopo o revisor pode explorar. Se quiser: (3) fluxo de cadastro pendente, (4) exclusão de conta LGPD, (5) login social.

---

## 3. Anúncios (Ads)

**Pergunta:** Seu app contém anúncios?

**Resposta:** `Não, meu app não contém anúncios`

Justificativa: o app não exibe qualquer forma de publicidade. Não usa AdMob, IronSource, AppLovin ou similar.

---

## 4. Classificação etária (IARC)

Questionário oficial do **International Age Rating Coalition**. As respostas abaixo levam a **Livre (L) — Geral / 3+**.

| Categoria | Pergunta resumida | Resposta |
|---|---|---|
| **Violência** | Existe violência? | **Não** |
| **Sangue / gore** | Tem representação de sangue? | **Não** |
| **Conteúdo sexual** | Nudez ou conteúdo sexual? | **Não** |
| **Linguagem imprópria** | Palavrões? | **Não** |
| **Apostas e jogos de azar** | Simula apostas com dinheiro real? | **Não** (módulo financeiro registra mensalidades/estoque, não joga) |
| **Compras dentro do app** | Tem in-app purchases? | **Não** |
| **Conteúdo digital comprável** | Vende moedas/itens digitais? | **Não** |
| **Drogas, álcool, tabaco** | Mostra consumo? | **Não** |
| **Crime real** | Referência a crimes reais? | **Não** |
| **Discriminação e ódio** | Promove ódio? | **Não** |
| **Religião** | Tem temática religiosa? | **Sim** (Espiritismo / Doutrina Espírita — religião lícita reconhecida) |
| **Política** | Temática política partidária? | **Não** |
| **Localização do usuário** | Compartilha localização? | **Não** (sem GPS) |
| **Conteúdo gerado por usuários** | Usuários publicam conteúdo visível a outros? | **Sim** (Avisos — posts/comentários visíveis só dentro da comunidade fechada; moderação por admins) |
| **Compartilhamento de PII** | Compartilhamento livre de PII com estranhos? | **Não** (comunidade fechada, requer aprovação) |
| **Comunicação entre usuários** | Chat/mensagens? | **Sim, limitado** (comentários em avisos — sem DM/chat direto) |

> **Categoria Religião:** conteúdo educativo e prático de tradição religiosa legal (Espiritismo/Doutrina Espírita) é classificado como **Livre**. Se houver subcampos sobre "violência ritual", responda **Não** — o app trata apenas de aspectos culturais, educativos e organizacionais.

**Resultado esperado:** Livre / Geral / 3+.

---

## 5. Público-alvo e conteúdo (Target audience and content)

**Pergunta 1: A qual público-alvo seu app se destina?**

Marcar **somente**:
- ☑️ **18 anos ou mais**

Justificativa: o app gerencia uma comunidade espírita com mensalidades, gestão financeira e dados sensíveis (CPF, RG). É dirigido a frequentadores adultos do centro.

**Pergunta 2: O app é projetado especificamente para crianças?** → `Não`

**Pergunta 3: O app contém conteúdo que possa atrair crianças?** → `Não`

Justificativa: interface utilitária/administrativa, sem mascotes, personagens cartoon ou gamificação infantil. Os jogos educativos têm visual adulto e temática religiosa.

**Pergunta 4: Avisos / declarações**
- ☑️ App **não** se destina a crianças e **não** está sujeito ao COPPA (US) nem ao GDPR Kids (EU)

---

## 6. Apps e jogos para a família (Designed for Families)

**Não se inscrever.** O Lar Nice não é direcionado a crianças.

---

## 7. Notícias

**Resposta:** `Não`

---

## 8. COVID-19 / Contact Tracing

**Resposta:** `Não, o app não rastreia contatos nem fornece informações relacionadas a COVID-19`

---

## 8.1 Declaração de saúde (Health declaration)

**Pergunta:** Seu app é um aplicativo de saúde ou bem-estar?

**Resposta:** `Não`

Justificativa: o Lar Nice é uma plataforma de gestão de comunidade religiosa/espírita. Não oferece serviços médicos, diagnósticos, rastreamento de saúde ou conexão com profissionais de saúde. Se pedir detalhes, marcar: não rastreia sintomas/condições/tratamentos, não oferece consultas/telemedicina, não oferece info sobre medicamentos, não rastreia exercício/sono/nutrição.

---

## 9. Dados confidenciais e ações dispositivas

**Pergunta:** Acessa SMS, ligações ou dados sensíveis do Android?

**Resposta:** `Não`

Justificativa: o app pede permissões padrão (notificações, câmera para foto de perfil, galeria para upload) — nenhuma permissão `SMS_*`, `CALL_*` ou de dados confidenciais.

---

## 9.1 Declaração de permissões — Fotos e vídeos

Acesso: Conteúdo do app → **Permissões confidenciais** → **Fotos e vídeos**.

**Resposta a colar:**

```
O Lar Nice solicita acesso à galeria de fotos e à câmera apenas quando o usuário toca explicitamente em ações como "Selecionar foto", "Tirar foto" ou "Adicionar imagem". O acesso é usado para quatro finalidades, todas iniciadas pelo próprio usuário:

1) Foto de perfil — usuário escolhe foto da galeria ou tira foto com a câmera para o próprio perfil.
2) Anexos em avisos — administradores e membros com permissão podem anexar imagens ao publicar avisos no mural da comunidade.
3) Imagens em materiais de estudo — administradores podem anexar imagens em itens da biblioteca de materiais.
4) Fotos de produtos do estoque — administradores podem fotografar produtos do estoque interno para identificação.

Nenhuma foto é acessada sem ação direta do usuário. As imagens são armazenadas no Firebase Storage do projeto, criptografadas em trânsito via HTTPS/TLS.
```

**Funcionalidade principal selecionada:** `Outros` (ou "Conteúdo criado no app" se disponível)

---

## 9.2 Apps governamentais

**Resposta:** `Não`

Justificativa: app desenvolvido por um desenvolvedor independente para gestão de uma comunidade religiosa privada (Centro Espírita). Não associado a entidade governamental.

---

## 10. Segurança de dados (Data safety)

**Coleta de dados?** `Sim`
**Compartilha dados com terceiros?** `Não` (Firebase é processador de infra, não "compartilhamento")
**Dados criptografados em trânsito?** `Sim` (HTTPS/TLS via Firebase)
**Usuários podem solicitar exclusão?** `Sim` (botão "Excluir minha conta" no perfil)

### Tipos de dados coletados

**Informações pessoais:**
- ☑️ Nome — obrigatório, conta de usuário, cripto em trânsito, usuário pode excluir
- ☑️ Email — obrigatório, conta de usuário, cripto em trânsito, usuário pode excluir
- ☑️ Telefone — opcional, conta de usuário, cripto em trânsito, usuário pode excluir
- ☑️ Endereço — opcional, conta de usuário, cripto em trânsito, usuário pode excluir
- ☑️ Documento (CPF/RG) — opcional, identificação no centro, cripto em trânsito **e em repouso (AES-256-GCM)**, usuário pode excluir

**Fotos e vídeos:**
- ☑️ Fotos — opcional (perfil, upload em avisos), cripto em trânsito, usuário pode excluir

**Arquivos e documentos:**
- ☑️ Arquivos — funcionalidade do app (uploads PDF), cripto em trânsito

**Atividade no app:**
- ☑️ Interações no app — progresso nos jogos, RSVPs, comentários, cripto em trânsito

**Identificadores:**
- ☑️ ID de instalação único — token de push, cripto em trânsito, usuário pode excluir

**Não marcar:** ❌ Localização · ❌ Histórico web · ❌ Histórico de apps · ❌ Dados financeiros bancários · ❌ Áudio gravado · ❌ Saúde e condicionamento

---

## Checklist final

**Presença na loja:**
- [x] Nome do app: `Lar Nice` (publicado via API)
- [x] Descrição breve (publicada via API)
- [x] Descrição completa (publicada via API)
- [x] Ícone 512×512 (publicado via API)
- [x] Feature graphic 1024×500 (publicado via API)
- [ ] Mínimo 2 screenshots de celular (⚠️ tirar — só obrigatório pra produção)
- [ ] Categoria: Estilo de vida
- [ ] Email de contato

**Conteúdo do app:**
- [ ] Política de Privacidade (URL acima) — colar
- [ ] Termos de Uso (URL acima) — colar
- [ ] Exclusão de conta (URL acima) — colar em Segurança de dados
- [ ] Conta de teste criada e pré-aprovada no Firestore
- [ ] Credenciais de teste em "Acesso ao app"
- [ ] Anúncios: Não
- [ ] Classificação etária: questionário → Livre (L)
- [ ] Público-alvo: 18+
- [ ] App para família: Não
- [ ] Notícias: Não
- [ ] Declaração de saúde: Não
- [ ] Permissões — Fotos e vídeos declaradas
- [ ] Segurança de dados: questionário completo

**Teste interno:**
- [x] AAB uploadado (`eas submit ... --profile production-lar-nice`, track internal)
- [ ] Iniciar lançamento (sai de rascunho)
- [ ] Adicionar testadores + link de opt-in
