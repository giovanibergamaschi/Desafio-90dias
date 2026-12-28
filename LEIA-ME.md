# Desafio 90 Dias — Giovani x Bruno

Primeira versão do aplicativo web instalável (PWA), com:
- login por e-mail e senha;
- perfil individual Giovani / Bruno;
- registro de corrida, caminhada e outras atividades;
- registro de pesagens;
- ranking por perda percentual, distância e tempo ativo;
- pontuação geral;
- sincronização em tempo real via Supabase.

## 1. Criar o banco online
1. Acesse https://supabase.com e crie um projeto.
2. Abra **SQL Editor** > **New query**.
3. Copie todo o conteúdo de `supabase-schema.sql`, cole e execute.
4. Em **Project Settings > API**, copie a **Project URL** e a chave **anon/public**.

## 2. Configurar o aplicativo
1. Abra `index.html` em um editor.
2. No começo do bloco `<script type="module">`, encontre:
   - `SUPABASE_URL`
   - `SUPABASE_ANON_KEY`
3. Substitua os textos `COLE_AQUI...` pelos valores do seu projeto.
   Use somente a chave anon/public. Nunca coloque `service_role` no site.

## 3. Publicar no GitHub Pages
1. Crie um repositório público chamado `desafio-90-dias`.
2. Envie os arquivos desta pasta para a raiz do repositório:
   `index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`, `supabase-schema.sql`.
3. Em Settings > Pages, escolha Deploy from a branch, `main`, `/ (root)`.
4. Abra o endereço GitHub Pages gerado.

## 4. Criar os dois acessos
1. Giovani cria uma conta com seu e-mail e senha.
2. Ao entrar pela primeira vez, o app pede o nome exato `Giovani`.
3. Bruno cria outra conta e escolhe `Bruno`.
4. Os dois passam a visualizar o mesmo placar e os registros compartilhados.

Se a confirmação de e-mail estiver ativa no Supabase, cada um deve confirmar o e-mail antes de entrar. Para facilitar o primeiro teste, pode desativar temporariamente a confirmação em Authentication > Providers > Email, mas reative depois se preferir.

## Regras atuais (provisórias)
- Período aceito: 01/01/2027 a 31/03/2027.
- Quilômetros: apenas Corrida + Caminhada.
- Tempo ativo: duração de todas as atividades.
- Perda de peso: percentual entre primeira e última pesagem dentro do período; o app também exibe kg.
- Geral: 2 pontos para 1º, 1 ponto para 2º; empate vale 1 ponto para cada.
- Registros sem comprovação, conforme combinado.

## Observações da primeira versão
- O app é um protótipo funcional inicial, ainda sem edição/exclusão de lançamentos, gráficos detalhados ou validação antifraude.
- Para a categoria de peso, o cálculo considera a primeira e a última pesagem registradas no período.
- A chave anon/public é própria para uso no navegador; a segurança é feita pelas políticas RLS do banco.
- O ranking pode ficar sem vencedor até haver dados suficientes nas categorias.
