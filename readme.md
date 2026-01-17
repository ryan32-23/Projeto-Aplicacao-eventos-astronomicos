# 🌠 Aplicação de Eventos Astronômicos

  

Uma aplicação em **JavaScript** que consulta e exibe informações sobre chuvas de meteoros visíveis em tempo real, mostrando quais estão visíveis hoje e as próximas a serem vistas.

  

## 📚 Objetivo do Projeto

  

Este projeto foi desenvolvido como prática dos conceitos aprendidos em JavaScript, incluindo:

- ✅ **Módulos ES6** (import/export)

- ✅ **Estruturas** (condição/repetição)

- ✅ **Arrow Functions e Funções Simples**

- ✅ **Manipulação de Datas**

- ✅ **Métodos de Array** (filter, forEach)

- ✅ **Organização de Código** com separação de responsabilidades

- ✅ **Manipulação de Strings** (padEnd, interpolação)

  

## 📋 Estrutura do Projeto

  

```

Projeto-Aplicacao-eventos-astronomicos/

├── index.js # Arquivo principal da aplicação

├── package.json # Dependências do projeto

├── data/

│ └── chuva-de-meteoros.js # Base de dados das chuvas

└── funcoes/

├── funcoesInterface.js # Funções de exibição/interface

└── funcoesLogicas.js # Funções de lógica do negócio

```

  

### Descrição dos arquivos

  

-  **index.js**: Organiza a aplicação, filtrando as chuvas de meteoros por data

-  **data/chuva-de-meteoros.js**: Array com informações de todas as chuvas de meteoros

-  **funcoes/funcoesLogicas.js**: Contém a lógica de filtro por data e formatação

-  **funcoes/funcoesInterface.js**: Responsável pela formatação e exibição dos dados

  

## 💡 Conceitos de JavaScript Aplicados

  

### 1. Módulos ES6

```javascript

// Importação

import { verificaChuvaVisivelPorData } from  "./funcoes/funcoesLogicas.js";

  

// Exportação

export  const  minhaFuncao = () => { /* ... */ };

```

  

### 2. Métodos de Array

```javascript

// Filter - seleciona apenas chuvas visíveis

const  chuvasVisiveisHoje = colecaoChuvasDeMeteoros.filter(

(chuva) =>  verificaChuvaVisivelPorData(chuva, dataAtual)

);

  

// forEach - itera sobre cada chuva

lista.forEach(imprimeChuva);

```

  

### 3. Arrow Functions

```javascript

const  imprimeChuva = (chuva) => {

// lógica da função

};

```

  

### 4. Template Literals

```javascript

console.log(`${nome} - ${intensidade} - ${hemisferio}`);

```

  

### 5. Manipulação de Datas

```javascript

const  dataInicio = new  Date(chuva.inicio + '/' + anoAtual);

```

  

## 📊 Saída da Aplicação

  

A aplicação exibe:

  

1.  **Chuvas de meteoros visíveis hoje**

- Nome da chuva

- Intensidade

- Hemisfério (Norte/Sul)

- Período de visualização

  

2.  **Próximas chuvas de meteoros** (próximos 2 meses)

  

Exemplo de saída:

```

Chuva de meteoros

  

Encontramos 2 chuvas de meteoros que podem ser vistas hoje

  

NOME DA CHUVA - INTENSIDADE - HEMISFÉRIO - PERÍODO

Leo Minorídeos de Dezembro - 2 (Média) - Norte - 05/12 à 04/02

Coma Berenicídeos - 1 (Fraca) - Norte - 12/12 à 23/01

```

  

## 🔍 Funcionalidades Principais

  

### Verificar Chuva Visível por Data

Verifica se uma chuva de meteoro está visível em uma data específica, considerando:

- Períodos que atravessam o ano novo

- Hemisfério (Norte/Sul)

  

### Verificar Chuva Próxima

Identifica chuvas de meteoros que serão visíveis nos próximos 2 meses

  

### Formatar e Exibir Dados

Exibe os dados de forma organizada e legível em formato tabular

  

## 📚 Recursos de Aprendizado

  

Este projeto é excelente para praticar:

- Separação de responsabilidades em funções

- Organização de código em módulos

- Trabalho com arrays e objetos

- Lógica de datas em JavaScript

- Boas práticas de nomenclatura