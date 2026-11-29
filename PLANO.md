# RP Codex: auditoria e plano de evolução

Data: 29/11/2026

## 1. Auditoria (etapa 1)

### O que há no repositório
| Arquivo | Situação |
|---|---|
| `index.html` | Aplicação atual, em um único arquivo, sem bibliotecas externas |
| `sw.js`, `manifest.webmanifest`, ícones | Uso sem internet e instalação |
| `RP Codex.html` | **Versão antiga**, ainda publicada |

**Atenção ao `RP Codex.html`:** ele fica no mesmo endereço-base do app novo. O app antigo grava em `localStorage`, e o novo passou a gravar no IndexedDB. O que for editado na página antiga não aparece na nova. Recomendação: exportar um backup e depois apagar esse arquivo do repositório.

### Onde ficam os dados
- No navegador de cada pessoa (IndexedDB `rpcodex`, com `localStorage` como alternativa).
- **Nenhum personagem está no repositório.** Para auditar os seus registros, use a Central de personagens no seu navegador.
- Cada mundo guarda fichas, imagens, histórico (20 versões por ficha, 300 no total) e é exportado em um arquivo `.json`.

### O que não existia antes desta etapa
- Contas, servidor, banco compartilhado, permissões e Discord.
- A tela de esquecidos só listava nomes, sem ações.
- Situação cadastral, data de criação e registro de reintegração.

### Pontos ainda em aberto
- No mapa de relações, o tipo do vínculo só aparece ao passar o mouse; tocar na linha não faz nada.
- Não há campo de documentos associados.
- Fichas antigas não têm data de criação. O app mostra "não registrada" e não inventa uma.
- Os testes automáticos cobrem as principais ações, mas não substituem uma revisão botão por botão no uso real.

## 2. Critérios de classificação (etapa 2)

| Motivo | Regra | Pode dispensar? |
|---|---|---|
| Em revisão | Marcado por você | Não |
| Inconsistência | Erro ou aviso do verificador | Não |
| Nunca utilizado | Nenhuma ficha usa ou cita, e não há família registrada | Sim |
| Incompleto | Falta imagem, descrição ou raça | Sim |
| Sem contexto | Sem profissão, grupo, cargo, cidade e nação | Sim |
| Sem atualização | Mais de 90 dias (ajustável); ignorado se não há data | Sim |
| Fora das histórias recentes | Já apareceu, mas não nos últimos eventos | Sim |

Nada é marcado como "abandonado". Um aviso dispensado volta se a ficha for alterada.

## 3. Entregue agora (etapa 3 e parte local da etapa 4)
- Central de personagens com listas, filtros, motivos e ações.
- Situações: Ativo, Em revisão, Arquivado, Disponível para associação. Arquivar não apaga e retira o personagem dos enredos gerados.
- Reintegração: revisar dados, completar profissão, organização, cidade, nação, relação, evento e missão, com registro obrigatório do que foi feito.

Ainda **não** há proprietário, reivindicação nem aprovação. Sem um servidor, qualquer pessoa poderia alterar esses dados no próprio navegador, o que seria apenas uma simulação.

## 4. Próximas etapas

Cada etapa só começa depois de a anterior ser testada.

### A. Preparação do servidor (parte da etapa 9, necessária antes da 5)
Proposta: **Supabase** (banco Postgres, login e funções no servidor). O site continua no GitHub Pages.

Tabelas previstas: `perfis`, `contas_discord`, `mundos`, `membros` (administrador, moderador, usuário), `personagens`, `vinculos`, `organizacoes`, `relacoes`, `reivindicacoes`, `auditoria`, `notificacoes`.

Regras:
- Políticas de segurança por linha (RLS) em todas as tabelas.
- Aprovação e transferência apenas por funções no banco que conferem o papel de quem chama.
- Um personagem tem no máximo um dono ativo, garantido por restrição no banco.
- O Discord ID vem da identidade confirmada pelo login, nunca de um campo digitado.
- Auditoria que usuários comuns não editam nem apagam.

### B. Login com Discord (etapa 5)
OAuth2 pelo Supabase Auth com PKCE. O Client Secret fica só no painel do Supabase. A sessão do usuário fica guardada no navegador, como é comum em sites estáticos; por isso todas as permissões são conferidas no servidor.

### C. Vínculos, relações, administração (etapas 6 a 8)
Reivindicar, aprovar, rejeitar, pedir correção, personagem principal, identidade digital, mapa de relações clicável e central administrativa.

### D. Migração e testes (etapas 9 e 10)
- Os dados locais continuam funcionando sem login.
- A publicação no servidor é uma ação manual, com backup antes e prévia do que será enviado.
- Blocos privados não são enviados sem escolha explícita.
- Mundos de demonstração ficam separados dos reais.

### E. Bot do Discord
Funções no servidor para conferir participação e cargos e enviar avisos aos canais configurados. Token do bot e webhooks ficam somente como segredos do servidor.

## 5. Configurações externas necessárias

1. Criar um projeto em supabase.com.
2. Criar uma aplicação no Discord Developer Portal.
3. No Discord, em **OAuth2 → Redirects**, cadastrar `https://<ref-do-projeto>.supabase.co/auth/v1/callback`.
4. No Supabase, em **Authentication → Providers → Discord**, ativar e colar Client ID e Client Secret.
5. No Supabase, liberar o endereço de retorno `https://santosxb.github.io/rp-codex/`.

Referência: https://supabase.com/docs/guides/auth/social-login/auth-discord

**Pode ser compartilhado:** URL do projeto e chave pública (`anon` ou publishable).
**Nunca colocar no repositório nem em conversas:** Client Secret, chave `service_role`, token do bot, senha do banco, webhooks.

## 6. Decisões pendentes
1. Quem será o administrador?
2. Para reivindicar um personagem, será obrigatório estar no servidor Discord?
3. Há limite de personagens por jogador?
4. O que os outros jogadores poderão ver de cada ficha?
