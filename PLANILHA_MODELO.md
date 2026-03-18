# MODELO DE PLANILHA — IFRS Rio Grande Bolsistas 2026
# Salve este arquivo como referência para montar as abas no Google Sheets
# O script inicializarPlanilha() cria as abas automaticamente

# ═══════════════════════════════════════════════════════════
# ABA: admins
# Usuários com acesso ao painel admin
# ═══════════════════════════════════════════════════════════

email                              | senha     | nome
-----------------------------------|-----------|---------------------------
admin@riogrande.ifrs.edu.br        | ifrs2026  | Administrador
direcao@riogrande.ifrs.edu.br      | ifrs2026  | Direção Geral


# ═══════════════════════════════════════════════════════════
# ABA: config
# Preenchida automaticamente pelo Apps Script ao salvar/publicar
# ═══════════════════════════════════════════════════════════

chave         | valor
--------------|----------------------------------------
numero        | 06
ano           | 2026
campus        | Rio Grande
status        | rascunho  (ou "publicado")
pdfNome       | Edital-Conjunto-2026.pdf
updatedAt     | 2026-03-12T10:00:00.000Z
jsonCompleto  | { ... JSON completo do edital ... }


# ═══════════════════════════════════════════════════════════
# ABA: projetos
# Preenchida automaticamente pelo Apps Script ao publicar
# ═══════════════════════════════════════════════════════════

id | nome                          | segmento      | coordenador      | email_coord                        | bolsas_json                           | requisitos                                | criterios_json                                                  | forma       | resumo
---|-------------------------------|---------------|------------------|------------------------------------|---------------------------------------|-------------------------------------------|-----------------------------------------------------------------|-------------|--------
1  | Monitoria de Cálculo I        | ensino        | Prof. Ana Lima   | ana.lima@riogrande.ifrs.edu.br     | [{"carga":"8","qtd":2},{"carga":"4","qtd":1}] | Cursando Engenharia a partir do 3º sem. | [{"desc":"Histórico acadêmico","pts":4},{"desc":"Entrevista","pts":6}] | presencial  | Monitoria de apoio aos estudantes de Cálculo I...
2  | Iniciação Científica em IA    | pesquisa      | Prof. Bruno Melo | bruno.melo@riogrande.ifrs.edu.br   | [{"carga":"12","qtd":1}]              | Conhecimento básico em Python.            | [{"desc":"Carta de intenção","pts":3},{"desc":"Currículo","pts":3},{"desc":"Entrevista","pts":4}] | remota | Pesquisa em modelos de IA...


# ═══════════════════════════════════════════════════════════
# ABA: coordenadores
# Preenchida automaticamente ao publicar — NÃO editar manualmente
# ═══════════════════════════════════════════════════════════

nome              | email                              | token            | projetos_ids
------------------|------------------------------------|-----------------|--------------
Prof. Ana Lima    | ana.lima@riogrande.ifrs.edu.br     | A1B2C3D4E5F6G7H8 | 1,5
Prof. Bruno Melo  | bruno.melo@riogrande.ifrs.edu.br   | Z9Y8X7W6V5U4T3S2 | 2,6


# ═══════════════════════════════════════════════════════════
# ABA: inscricoes
# Preenchida automaticamente ao finalizar inscrição do candidato
# ═══════════════════════════════════════════════════════════

protocolo    | timestamp                | nome           | email                             | matricula   | cpf             | nascimento | telefone        | curso          | semestre     | ano_letivo | projetos_ids | uploads_json | edital
-------------|--------------------------|----------------|-----------------------------------|-------------|-----------------|------------|-----------------|----------------|--------------|------------|--------------|--------------|-------
RG2026-AB1C2 | 2026-03-14T14:32:00.000Z | Maria Souza    | maria.souza@riogrande.ifrs.edu.br | 2023100001  | 000.000.000-00  | 2003-05-10 | (53) 99999-9999 | Eng. Civil     | 3º semestre  | 2026       | 1, 3         | {...}        | Edital 06/2026


# ═══════════════════════════════════════════════════════════
# ABA: resultados
# Preenchida pelo coordenador via painel
# ═══════════════════════════════════════════════════════════

protocolo    | email_candidato                   | projeto_id | projeto_nome            | resultado    | bolsa_atribuida | nota | posicao | justificativa
-------------|-----------------------------------|------------|-------------------------|--------------|-----------------|------|---------|---------------
RG2026-AB1C2 | maria.souza@riogrande.ifrs.edu.br | 1          | Monitoria de Cálculo I  | aprovado     | 8h              | 9.0  | 1       | Melhor desempenho na entrevista


# ═══════════════════════════════════════════════════════════
# ABA: assiduidade
# Preenchida mensalmente pelo coordenador
# ═══════════════════════════════════════════════════════════

mes_referencia | email_bolsista                    | nome_bolsista | projeto_id | projeto_nome           | status
---------------|-----------------------------------|---------------|------------|------------------------|----------
04/2026        | maria.souza@riogrande.ifrs.edu.br | Maria Souza   | 1          | Monitoria de Cálculo I | Confirmado


# ═══════════════════════════════════════════════════════════
# INSTRUÇÕES PARA CRIAR A PLANILHA
# ═══════════════════════════════════════════════════════════
#
# 1. Acesse sheets.google.com → Criar nova planilha
# 2. Renomeie a planilha para: "IFRS Bolsistas 2026"
# 3. No Apps Script (Code.gs), configure SPREADSHEET_ID
# 4. Execute a função inicializarPlanilha() uma vez
#    → Isso criará todas as abas automaticamente
# 5. Na aba "admins", ajuste os e-mails e senhas dos administradores
# 6. Pronto — o sistema já pode gravar dados nela
#
