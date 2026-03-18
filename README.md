# IFRS Rio Grande — Sistema de Bolsistas 2026

Sistema de gestão de inscrições para projetos de Ensino, Pesquisa, Extensão e Indissociáveis do IFRS Campus Rio Grande.

---

## Estrutura de arquivos

```
bolsistas-ifrs/
├── login.html           → Página 1: Acesso (Google OAuth ou e-mail institucional)
├── edital.html          → Página 2: Leitura do edital e declaração de ciência
├── dados.html           → Página 3: Dados pessoais do candidato
├── projetos.html        → Página 4: Seleção de projetos (até 3)
├── documentos.html      → Página 5: Upload de documentos por projeto
├── confirmacao.html     → Página 6: Confirmação e protocolo
├── admin.html           → Painel da Direção (restrito)
├── coordenador.html     → Painel do Coordenador (acesso por link único)
└── README.md            → Este arquivo
```

---

## PASSO A PASSO COMPLETO

### ETAPA 1 — Criar a Planilha Google Sheets

1. Acesse [sheets.google.com](https://sheets.google.com) com o e-mail institucional
2. Clique em **Planilha em branco**
3. Renomeie para **IFRS Bolsistas 2026**
4. Anote o **ID da planilha** — está na URL:
   ```
   https://docs.google.com/spreadsheets/d/[ESTE_É_O_ID]/edit
   ```

---

### ETAPA 2 — Criar a Pasta no Google Drive

1. Acesse [drive.google.com](https://drive.google.com)
2. Clique em **Novo → Pasta**
3. Nomeie: **Documentos Bolsistas 2026**
4. Abra a pasta e anote o **ID** — está na URL:
   ```
   https://drive.google.com/drive/folders/[ESTE_É_O_ID]
   ```

---

### ETAPA 3 — Configurar o Google Apps Script

1. Na planilha criada, clique em **Extensões → Apps Script**
2. Apague todo o conteúdo do editor
3. Cole o conteúdo completo do arquivo **Code.gs**
4. No topo do Code.gs, substitua:
   ```javascript
   var SPREADSHEET_ID  = 'COLE_O_ID_DA_SUA_PLANILHA_AQUI';
   var DRIVE_FOLDER_ID = 'COLE_O_ID_DA_PASTA_DRIVE_AQUI';
   var EMAIL_REMETENTE = 'bolsas@riogrande.ifrs.edu.br';
   ```
5. Salve o projeto (Ctrl+S) — dê o nome **IFRS Bolsistas Script**

#### 3a — Inicializar as abas da planilha

1. No Apps Script, selecione a função `inicializarPlanilha` no menu suspenso
2. Clique em **Executar**
3. Na primeira vez pedirá permissão — clique em **Revisar permissões → Avançado → Acessar (não seguro)** → **Permitir**
4. Verifique que as abas foram criadas na planilha: `config`, `projetos`, `inscricoes`, `resultados`, `admins`, `coordenadores`, `assiduidade`

#### 3b — Publicar como Web App

1. Clique em **Implantar → Nova implantação**
2. Clique no ícone de engrenagem → **App da Web**
3. Preencha:
   - **Descrição**: IFRS Bolsistas 2026
   - **Executar como**: Eu (seu e-mail institucional)
   - **Quem tem acesso**: Qualquer pessoa
4. Clique em **Implantar**
5. Copie a **URL do Web App** — será algo como:
   ```
   https://script.google.com/macros/s/AKfycb.../exec
   ```
6. Guarde esta URL — você vai precisar dela no próximo passo

---

### ETAPA 4 — Configurar o Google OAuth (para login dos candidatos)

1. Acesse [console.cloud.google.com](https://console.cloud.google.com)
2. Crie um projeto novo: **IFRS Bolsistas**
3. Vá em **APIs e Serviços → Credenciais**
4. Clique em **Criar credenciais → ID do cliente OAuth**
5. Tipo: **Aplicativo da Web**
6. Em **Origens JavaScript autorizadas**, adicione:
   - `https://SEU-USUARIO.github.io`
7. Em **URIs de redirecionamento autorizados**, adicione:
   - `https://SEU-USUARIO.github.io/bolsistas-ifrs/login.html`
8. Clique em **Criar** e copie o **ID do cliente**

---

### ETAPA 5 — Atualizar as URLs nos arquivos HTML

Abra cada arquivo e substitua os valores marcados:

#### `login.html`
```javascript
const GOOGLE_CLIENT_ID = 'SEU_CLIENT_ID.apps.googleusercontent.com';
// substitua pelo ID copiado no passo anterior
```

#### `admin.html`
```javascript
const APPS_SCRIPT_URL = 'https://script.google.com/macros/s/SEU_SCRIPT_ID/exec';
// substitua pela URL do Web App do Apps Script
```

#### `documentos.html`
```javascript
const APPS_SCRIPT_URL  = 'https://script.google.com/macros/s/SEU_SCRIPT_ID/exec';
const DRIVE_FOLDER_ID  = 'SEU_FOLDER_ID_AQUI';
// substitua pelos valores correspondentes
```

#### `confirmacao.html`
```javascript
// adicione no topo do script:
const APPS_SCRIPT_URL = 'https://script.google.com/macros/s/SEU_SCRIPT_ID/exec';
```

#### `coordenador.html`
```javascript
const APPS_SCRIPT_URL = 'https://script.google.com/macros/s/SEU_SCRIPT_ID/exec';
```

#### `Code.gs` (Apps Script)
```javascript
// linha final a ajustar — URL base do seu GitHub Pages:
var baseUrl = 'https://SEU-USUARIO.github.io/bolsistas-ifrs';
```

---

### ETAPA 6 — Subir no GitHub Pages

1. Acesse [github.com](https://github.com) e faça login (crie conta se necessário)
2. Clique em **New repository** (botão verde no canto superior direito)
3. Configure:
   - **Repository name**: `bolsistas-ifrs`
   - **Visibility**: Public ✓
   - **Add a README file**: NÃO marque (já temos o nosso)
4. Clique em **Create repository**
5. Na tela seguinte, clique em **uploading an existing file**
6. Arraste **todos os arquivos** de uma vez:
   - `login.html`, `edital.html`, `dados.html`, `projetos.html`
   - `documentos.html`, `confirmacao.html`
   - `admin.html`, `coordenador.html`
   - `README.md`
   - O **PDF do edital** (ex: `Retificado-em-12_03_Edital-Conjunto-2026-1.pdf`)
7. No campo **Commit changes**, escreva: `Versão inicial do sistema`
8. Clique em **Commit changes**

#### Ativar o GitHub Pages

1. No repositório, clique em **Settings** (última opção do menu)
2. Na barra lateral esquerda, clique em **Pages**
3. Em **Source**, selecione:
   - Branch: **main**
   - Pasta: **/ (root)**
4. Clique em **Save**
5. Aguarde ~1 minuto
6. O site estará disponível em:
   ```
   https://SEU-USUARIO.github.io/bolsistas-ifrs/login.html
   ```

---

### ETAPA 7 — Testar o sistema completo

#### Fluxo do Candidato
1. Acesse `login.html` → entre com e-mail `@riogrande.ifrs.edu.br`
2. Leia o edital → marque os 4 checkboxes → Continuar
3. Preencha os dados pessoais → Continuar
4. Selecione até 3 projetos → Continuar
5. Faça upload dos documentos → Finalizar
6. Verifique o protocolo na tela de confirmação
7. Verifique na planilha (aba `inscricoes`) se a linha foi registrada

#### Painel Admin
1. Acesse `admin.html`
2. Login: `admin@riogrande.ifrs.edu.br` / senha: `ifrs2026`
3. Preencha os dados do edital e faça upload do PDF
4. Adicione os projetos e coordenadores
5. Configure o cronograma
6. Clique em **Publicar edital**
7. Verifique se os e-mails dos coordenadores foram enviados

#### Painel do Coordenador
1. O coordenador recebe um e-mail com link único
2. Acessa `coordenador.html?token=TOKEN`
3. Visualiza candidatos, agenda entrevistas, preenche a ata

---

### ETAPA 8 — Atualizar o edital a cada ano

1. Abra `admin.html`
2. Use **Duplicar Edital** para copiar a estrutura do ano anterior
3. Atualize: número do edital, ano, datas do cronograma, projetos e PDF
4. Clique em **Publicar**
5. No GitHub, atualize os arquivos HTML se necessário (só se houver mudanças de layout)

---

## Credenciais padrão (altere antes de publicar!)

| Sistema | Usuário | Senha |
|---------|---------|-------|
| Admin   | admin@riogrande.ifrs.edu.br | ifrs2026 |
| Admin   | direcao@riogrande.ifrs.edu.br | ifrs2026 |

> ⚠️ **IMPORTANTE**: Altere as senhas na aba `admins` da planilha antes de publicar o sistema para produção.

---

## Suporte técnico

Em caso de dúvidas técnicas:
- Verifique o console do navegador (F12 → Console) para erros
- No Apps Script, use **Execuções** para ver logs de erros
- Contato: gabinete@riogrande.ifrs.edu.br
