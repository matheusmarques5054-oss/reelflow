# ReelFlow — base preparada para Vercel + Supabase

Esta pasta transforma o HTML original em um projeto Vite, necessário para carregar as variáveis `VITE_*` configuradas na Vercel e usar o cliente oficial do Supabase.

## O que está pronto
- Interface original preservada.
- Projeto Vite com comando de build para Vercel.
- Cliente `@supabase/supabase-js` inicializado usando `VITE_SUPABASE_URL` e `VITE_SUPABASE_ANON_KEY`.
- Indicador visual informa se as variáveis foram carregadas.

## O que ainda NÃO está pronto
- Não há login/autenticação de usuários.
- Contas, vídeos e agendamentos ainda não são salvos no banco.
- Não há OAuth da Meta nem publicação real no Instagram.
- Não coloque `sb_secret_`, App Secret ou tokens do Instagram no frontend.

## Deploy
Na Vercel, o projeto deve ser importado como um projeto Git (por exemplo, GitHub), com:
- Framework Preset: Vite
- Build Command: `npm run build`
- Output Directory: `dist`
- Install Command: `npm install`

As variáveis já cadastradas no projeto Vercel devem estar disponíveis para Production, Preview e Development. Depois de importar este código, faça um novo deploy.
