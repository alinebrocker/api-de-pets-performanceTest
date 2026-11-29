# api-de-pets-perfTest

# API de Pets — Testes de Performance com Apache JMeter

## Requisitos
- Apache JMeter 5.6.3 ou superior.
- Java compatível com a versão do JMeter.
- API de Pets em execução em `http://localhost:3000`.

O plano usa o **Open Model Thread Group nativo** do JMeter. Não é necessário instalar o plugin BlazeMeter Arrivals Thread Group.

## Estrutura dos testes
O plano executa os grupos em sequência:

1. **Preparação — Cadastro e Login:** cria um usuário com nome gerado e realiza o login. O token JWT é armazenado para uso nos testes.
2. **Carga Aberta:** agenda 5 chegadas por segundo durante 2 minutos. Cada chegada executa `POST /pets` e `GET /pets`.
3. **Carga Fechada:** executa com 10 usuários virtuais, ramp-up de 30 segundos e 5 iterações por usuário. Cada iteração executa `POST /pets` e `GET /pets`.

Os grupos são executados em sequência: preparação, carga aberta e carga fechada.

## Arquivos de resultados
Cada grupo de carga possui seu próprio arquivo JTL:

- `results/open-results.jtl`: resultados da carga aberta.
- `results/closed-results.jtl`: resultados da carga fechada.

Os arquivos JTL armazenam os resultados individuais das requisições. Cada grupo também possui um **Relatório Agregado** na interface do JMeter.

## Como executar
1. Inicie a API (https://github.com/alinebrocker/api-de-pets) em `http://localhost:3000`.
2. Abra `api-de-pets-perfTest.jmx` no Apache JMeter.
3. Verifique se os grupos de carga estão habilitados.
4. Clique em **Start** e aguarde a execução terminar.
5. Consulte os arquivos JTL na pasta `results` (Exemplo: "..\apache-jmeter-5.6.3\bin\results").


## Observações
- A URL da API está configurada como `http://localhost:3000` no plano de teste.
- O usuário de teste é gerado com o prefixo `aline_` e um timestamp.
- Se necessário, ajuste a variável `password` 
