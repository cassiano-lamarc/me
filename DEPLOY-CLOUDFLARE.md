# Migração do site Lamarc Tech para Cloudflare Workers

O site HTML/CSS/JS permanece intacto no repositório. O Worker `lamarc-tech-site` publica os assets estáticos, conservando as pastas e os projetos existentes. O Bela Cleide roda em um Worker separado, com uma rota específica no mesmo hostname.

## 1. Teste antes de mover o domínio

No Cloudflare > Workers & Pages > Create application > Workers > Import a repository, selecione cassiano-lamarc/me. Use:

| Campo | Valor |
| --- | --- |
| Worker name | lamarc-tech-site |
| Production branch | main |
| Root directory | / |
| Build command | (vazio) |
| Deploy command | npx --yes wrangler@4.176.2 deploy |
| Preview command (se usado) | npx --yes wrangler@4.176.2 preview |

A configuração padrão publica em workers.dev, sem tocar cassianolamarc.com.br. Teste a página inicial e as demais páginas (por exemplo /gheghe/, /me/, /entre-pautas/ e /Lamarc-english/). O menu lista também as duas entradas de Bela Cleide; esses dois links só passam a funcionar no domínio final quando a rota estiver ativa.

## 2. Preparar o domínio

- Se cassianolamarc.com.br ainda não estiver numa zona ativa da Cloudflare, adicione-o e siga as instruções de troca dos nameservers no registrador. Copie os registros existentes, incluindo MX e TXT; aguarde Active.
- Guarde os registros DNS que apontam para GitHub Pages para rollback. Não desative GitHub Pages ainda.
- Valide também as duas aplicações Angular no workers.dev do Worker belacleide-frontend, conforme a documentação do outro repositório.

## 3. Fazer o corte do domínio

1. Na zona ativa, verifique registros A/AAAA/CNAME de cassianolamarc.com.br existentes para GitHub Pages. Se impedirem criar o Custom Domain, remova somente os registros conflitantes do hostname no momento do corte. Não apague registros de e-mail ou outros subdomínios.
2. No Worker lamarc-tech-site, Settings > Build, altere o Deploy command para `npx --yes wrangler@4.176.2 deploy --config wrangler.production.jsonc`. Dispare um novo build. O Wrangler declara o Custom Domain e a Cloudflare provisiona DNS e TLS. Confirme Settings > Domains & Routes.
3. No Worker belacleide-frontend, altere o Deploy command para `npm run deploy:cloudflare -- --config wrangler.production.jsonc` e dispare novo deploy. Confirme a Route `cassianolamarc.com.br/agenda-beleza*`. Ela tem prioridade sobre o Custom Domain do site principal.
4. Teste HTTPS na página inicial, projetos existentes e URLs Bela Cleide cliente e estabelecimento; atualize páginas internas e confira assets. Se usa www, mantenha/ajuste o redirecionamento para o domínio sem www.
5. Somente após confirmar a migração, remova a associação do domínio em GitHub > Settings > Pages, se desejar desativar o Pages. O arquivo CNAME foi preservado nesta alteração para não interromper o Pages antes do corte.

Mantenha os comandos de produção com o arquivo wrangler.production.jsonc nos próximos deploys.

## Rollback

Se o site principal falhar, remova o Custom Domain do Worker e a Route do Bela Cleide no painel; restaure os registros DNS salvos do GitHub Pages e volte ao Deploy command de teste em ambos os Workers antes de disparar novos builds. Caso só o Bela Cleide falhe, não altere o DNS do site principal: investigue o Worker específico e restaure a versão anterior ou retire apenas sua Route. A migração de hospedagem não exige alterações na API, que será publicada em outra etapa.

Referências oficiais:
- https://developers.cloudflare.com/workers/ci-cd/builds/configuration/
- https://developers.cloudflare.com/workers/configuration/routing/custom-domains/
- https://developers.cloudflare.com/workers/configuration/routing/routes/
- https://developers.cloudflare.com/workers/static-assets/binding/
