# Política de segurança

## Versões com suporte

Apenas a versão da branch `main` recebe correções de segurança.

## Como reportar uma vulnerabilidade

**Não abra uma issue pública** nem comente em PRs sobre falhas de segurança.

Use o relato privado do GitHub: na página do repositório, vá em **Security → Report a vulnerability** (ou acesse <https://github.com/henrique-molinari/extrato.io/security/advisories/new>).

Inclua, se possível:

- descrição da falha e do impacto;
- passos para reproduzir (requisição, arquivo OFX, perfil de usuário usado);
- versão ou commit afetado;
- sugestão de correção, se tiver.

## O que esperar

- confirmação do recebimento em até **7 dias**;
- avaliação e plano de correção em até **30 dias**, dependendo da gravidade;
- aviso quando a correção for publicada.

Pedimos que a falha não seja divulgada publicamente antes da correção.

## Escopo

Entram: autenticação (JWT e refresh token), autorização por perfil, importação de OFX, exportação (CSV/XLSX), API e frontend.

Ficam de fora: ataques de negação de serviço, engenharia social e problemas em dependências de terceiros sem impacto demonstrável no projeto.

## Boas práticas do projeto

- Segredos ficam em `env/.env`, fora do Git.
- Os usuários de teste (`*@ofx.com`) existem só para desenvolvimento e devem ser trocados ou desativados em produção.

Este projeto é proprietário (veja [LICENSE](LICENSE)); testes de segurança só são autorizados em instalações próprias e com dados fictícios.
