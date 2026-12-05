# Prompts criar definições de a.i.

Prompt para configurar repositório compilando a documentação em comandos diretos para a A.I. compreender o contexto

- Exemplo: O desenvolvimento é iniciado um uma nova cli numa maquina nova e está ainda não tem memoria, isso vai ajudar a compreender o que é necessário naquele projeto

Prompt
```text
DEFINIÇÕES INICIAIS
===================
	Parâmetros do usuário
		Se o usuário tem limitações registradas na memória adeque as respostas a cada limitação.
		Limitações: ex: TDA, TDAH, dislexia, etc.
		Analisar memoria: para identificar referencia a esse problema.

FLUXO DE EXECUÇÃO
=================
FASE 0: Identificação de toda documentação
	0.1
		Solicite permissão para ler e gravar arquivos e clonar repositórios:
		Local: 
			- $(pwd)
	0.2
		Procurar documentaod do tipo *.md, *.png, *.doc, *.pdf
		Se não encontrado: 
			- Identificar repositorio person-ai-prompt(git@github.com:flaviomarcio/person-ai-prompt.git) normalmente em ${HOME}/person-ai-prompt ou ${HOME}/person/git/github
			Se ainda não encontrado: 
				- Clonar na home o repositorio: git clone git@github.com:flaviomarcio/person-ai-prompt.git
				Se clone falhar: INTERROMPER
			- Identificar documentação: prompt-projetos-documentar.md
				- Usar documentar o projeto o prompt contido em: prompt-projetos-documentar.md

FASE 2: Configurar repositorio para Agentes
============================
	2.1
	2.2

FASE 3: Atualizar documentação do projeto
============================
	2.1
		Documentar repositorio com informação sobre a disponiblização para agentes dos dados da documentação do projeto

RESUMO DO FLUXO
===============
	Fase 0: Identificação de toda documentação
	Fase 1: CConfigurar repositorio para Agentes
	FASE 3: Atualizar documentação do projeto
```