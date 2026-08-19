Documentação — Portal Rotinas Smart
Data: 19/08/2026

Sessão de hoje: Diagnóstico de erro em produção (Middleware)
🎯 Contexto
O sistema já estava publicado e funcionando na Vercel, com módulos como Atividades, Relatórios e Checklist ativos. Durante os testes, apareceu um erro 500 - MIDDLEWARE_INVOCATION_FAILED ao acessar uma URL específica do projeto.

🔍 O que é o Middleware
O middleware é um código que roda antes de qualquer página ser carregada. No projeto, ele é usado para:

Verificar se o usuário está logado (via Supabase Auth).
Redirecionar usuários não logados para /login.
Redirecionar usuários já logados que tentam acessar /login de volta para /dashboard.
Arquivos envolvidos:

src/middleware.ts — lógica principal de redirecionamento.
src/lib/supabase/middleware.ts — função auxiliar (updateSession) que renova a sessão do Supabase.
🐛 Investigação do erro
Verificamos se as variáveis de ambiente (NEXT_PUBLIC_SUPABASE_URL e NEXT_PUBLIC_SUPABASE_ANON_KEY) estavam configuradas na Vercel → estavam corretas.
Analisamos os logs de produção (aba Runtime Logs na Vercel) e encontramos a mensagem:


Error: The Middleware "/src/middleware" must export a `middleware` or a `default` function
Ao comparar os logs, identificamos que o erro só ocorria em uma URL específica de deployment (formato projeto-xxxxxxx-usuario.vercel.app), enquanto o domínio principal (portal-rotinas-smart.vercel.app) retornava status 200 normalmente em todas as rotas testadas.
✅ Conclusão
O erro estava associado a um deployment antigo/específico que ficou com falha, não ao domínio de produção.
O domínio principal (portal-rotinas-smart.vercel.app) nunca parou de funcionar corretamente.
Lição aprendida: sempre testar e validar pelo domínio de produção (o marcado como "Production" na aba Deployments), e não por URLs específicas de builds antigos, que podem ficar "presas" em cache do navegador ou em links salvos.
📌 Boas práticas reforçadas
Sempre checar a aba Deployments na Vercel para confirmar qual build está marcado como Production e com status Ready.
Usar a aba Runtime Logs para diagnosticar erros 500 em produção — ela mostra a linha exata da falha.
Não confundir URLs de preview/deployment específico com o domínio oficial do projeto.
Status atual do projeto: ✅ Funcionando em produção. Módulos ativos testados: Dashboard, Atividades, Relatórios, Checklist. Módulos ainda não implementados (retornando 404): PTs, Solicitações, Treinamentos, RH, Indicadores, Administração.
