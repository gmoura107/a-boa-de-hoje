<p align="center">
  <img src="assets/banner.jpg" alt="A Boa de Hoje: o que tá rolando hoje no Rio" width="100%">
</p>

# A Boa de Hoje

App de eventos e rede social da noite do Rio de Janeiro. Mostra o que está acontecendo hoje na cidade (shows, festas, rodas de samba, baladas), organizado por estilo musical e por região, com as casas onde cada evento acontece e quem da sua galera vai. Cada evento é chamado de "boa".

**Em produção na web: [aboadehoje.com.br](https://aboadehoje.com.br)**

> O código-fonte deste projeto é privado. Este repositório é uma vitrine: apresenta o produto e as principais tecnologias, sem detalhes internos. Se quiser conversar sobre o projeto, fale comigo (contato no final).

## O que o app faz

- **Agenda de eventos** do dia, da semana e do mês, com filtro por estilo (samba, pagode, funk, rap, rock, eletrônica e outros) e por região da cidade.
- **Página de cada evento** com data, horário, local, entrada, classificação etária, descrição e link para comprar o ingresso com o produtor.
- **Casas de evento e mapa** do Rio, para ver o que rola em cada lugar e perto de você.
- **Comunidade**: feed, marcar presença ("Tô ON"), ver quais amigos vão, check-ins e conquistas.
- **Área do produtor** para cadastrar e divulgar eventos.
- **Assinatura VIP.**
- **Painel administrativo** para aprovar eventos, acompanhar a saúde do sistema e moderar o conteúdo.

## Tecnologias

- **Flutter e Dart** para o app (web, Android e iOS), com Riverpod para estado e go_router para navegação.
- **Supabase** (PostgreSQL, autenticação e armazenamento de arquivos) no back-end.
- **Mapa próprio** feito com flutter_map e dados do OpenStreetMap empacotados no app: ruas, áreas e relevo do Rio são lidos em pedaços conforme o zoom, com os eventos e as casas por cima.
- **Python com apoio de IA** para manter a agenda de eventos atualizada.
- **Testes automatizados e integração contínua** com GitHub Actions.

## Em números

- Mais de 300 arquivos Dart no app.
- Mais de 280 arquivos de teste automatizado, rodando a cada envio ao repositório.

## Status

- **Web:** no ar, em [aboadehoje.com.br](https://aboadehoje.com.br).
- **Android e iOS:** o app já é construído para as duas plataformas, mas ainda não foi publicado nas lojas.

## Contato

Projeto de **Guilherme Moura Sartorio** ([@gmoura107](https://github.com/gmoura107)), Rio de Janeiro.

- LinkedIn: [Guilherme Moura Sartorio](https://www.linkedin.com/in/guilherme-moura-sartorio-a811a1207/)
- Site do projeto: [aboadehoje.com.br](https://aboadehoje.com.br)
