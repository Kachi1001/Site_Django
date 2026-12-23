# Site Django

Interface web de um sistema interno para uma empresa de engenharia, feita entre 2024 e 2025. Trabalha junto com a [API Django](https://github.com/Kachi1001/API_Django).

> **Projeto encerrado.** Não está mais em uso e fica aqui como registro da minha evolução. O histórico foi reescrito para retirar configurações e arquivos internos.

## Módulos

| Módulo | Para que servia |
|---|---|
| Almoxarifado | EPIs, produtos e fichas |
| Curriculos | Candidatos e entrevistas |
| Depto_pessoal | Colaboradores, horas e férias |
| Lancamento_obra | Diários e atividades de obra |
| Reservas | Salas e veículos |
| Financeiro, Obra, Ti, Ajuda | Apoio às demais áreas |

## Como foi feito

- **Django** com templates, Bootstrap e JavaScript, em PostgreSQL.
- **Módulos encontrados sozinhos:** toda pasta com `urls.py` vira um app instalado.
- **Permissões por função** com `django-role-permissions`.
- **Proxy para a API**, para o navegador falar com um endereço só.

## Configuração

Copie `.env.example` para `.env`, preencha os valores e instale o `requirements.txt`. O sistema dependia de bancos internos que não acompanham o repositório, então ele serve para leitura do código, não como demonstração pronta.
