<div align="center">

# Denúncias Urbanas

### Problemas da cidade merecem um canal organizado.

Uma plataforma web para registrar ocorrências urbanas, indicar onde elas acontecem e acompanhar seu andamento — com informações centralizadas para cidadãos e equipes responsáveis.

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Django](https://img.shields.io/badge/Django-6.0-092E20?logo=django&logoColor=white)](https://www.djangoproject.com/)
[![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)
[![License](https://img.shields.io/badge/projeto-acadêmico-informational)](#sobre-o-projeto)

<br />

![Página inicial do sistema Denúncias Urbanas, com chamadas para registrar ocorrências e indicadores](docs/screenshots/home.png)

</div>

## O que é

O **Denúncias Urbanas** aproxima moradores e gestão pública por meio de um fluxo digital para comunicar problemas que afetam o dia a dia da cidade. Em vez de depender de comentários dispersos em redes sociais, a ocorrência fica registrada com categoria, descrição, localização e, quando disponível, evidências em imagem.

O sistema foi desenvolvido como projeto do **Curso de Desenvolvedor Full Stack do Senac**, com foco em ocorrências de infraestrutura e serviços urbanos.

## Como funciona

1. **Escolha o tipo de problema** — por exemplo, iluminação, infraestrutura, limpeza urbana, abastecimento, meio ambiente ou transporte.
2. **Descreva a ocorrência** — informe o que aconteceu e onde; selecione o ponto no mapa ou use a localização do dispositivo.
3. **Adicione evidências** — anexe até cinco fotos para ajudar a contextualizar o relato.
4. **Envie e acompanhe** — registre a denúncia identificada ou anônima e consulte seu status: pendente, em análise ou resolvida.

> A plataforma organiza o registro e o acompanhamento de problemas urbanos. Ela não substitui os canais oficiais de emergência ou atendimento imediato da sua cidade.

## Funcionalidades

### Para cidadãos

- Cadastro e autenticação de usuários.
- Registro de ocorrências por categoria, com descrição e localização.
- Seleção do local em mapa interativo, captura da localização atual e preenchimento por endereço.
- Anexo de até cinco imagens por denúncia.
- Opção de envio anônimo.
- Consulta de denúncias recentes, mapa de ocorrências e filtro por categoria.
- Acompanhamento das denúncias identificadas e dos status disponíveis.

### Para equipes responsáveis

- Painel administrativo com indicadores e lista de ocorrências.
- Atualização do status das denúncias entre pendente, em análise e resolvida.
- Organização das demandas por categoria, localização e órgão responsável.
- Visão geográfica das ocorrências que possuem coordenadas.

## Telas do sistema

### Registro de ocorrência

O formulário reúne categoria, localização, descrição, envio de fotos e a opção de registro anônimo. O mapa aparece ao lado do formulário na aplicação; foi omitido deste recorte porque o provedor de mapas não carregou no ambiente usado para a captura.

![Formulário de registro de denúncia](docs/screenshots/registro.png)

### Consulta de denúncias

As ocorrências podem ser consultadas em cartões com categoria, localização e status, além das abas para alternar entre todas as denúncias e as denúncias identificadas do usuário.

![Lista de denúncias com filtros e status](docs/screenshots/ocorrencias.png)

### Painel de gestão

O painel reúne indicadores, gráficos de status e uma tabela para a equipe acompanhar e atualizar as ocorrências.

![Painel administrativo de gestão de denúncias](docs/screenshots/painel.png)

> As capturas mostram telas diferentes do sistema e foram feitas em ambiente local com dados fictícios de demonstração. Os totais e as ocorrências exibidos não representam dados reais.

## Tecnologias

| Camada | Tecnologias |
| --- | --- |
| Interface | HTML, CSS e JavaScript |
| Aplicação web | Python e Django |
| Banco de dados | MySQL/MariaDB; configuração compatível com outras URLs de banco suportadas pelo projeto |
| Mapas e geocodificação | Leaflet, mapas CARTO/OpenStreetMap e Nominatim |
| Execução e deploy | Docker, Docker Compose e configuração para Railway |

## Sobre o projeto

O projeto foi criado para demonstrar como um canal digital pode tornar mais claro o registro de problemas urbanos e facilitar a consulta das ocorrências. As informações são organizadas para dar contexto ao relato e permitir que cidadãos e equipes acompanhem seu andamento.

**Escopo:** ocorrências urbanas não emergenciais, como problemas em vias, iluminação, limpeza, transporte e serviços relacionados à infraestrutura da cidade.
