# tutor-backend-notebooklm

![Status](https://img.shields.io/badge/status-concluído-brightgreen)
![Foco](https://img.shields.io/badge/foco-backend-blue)
![Stack](https://img.shields.io/badge/stack-Java%20%7C%20SQL%20%7C%20SpringBoot-orange)

## 🚀 Sobre o Projeto

Este projeto explora o uso da IA como ferramenta ativa de aprendizado para desenvolvimento backend, com foco em Java, SQL e Spring Boot.

O diferencial está na aplicação de engenharia de prompts e análise crítica das respostas, transformando a IA em um tutor técnico capaz de explicar, corrigir e sugerir melhorias em código.

---

## 📌 Contexto

Este projeto foi desenvolvido com o objetivo de explorar o uso da Inteligência Artificial como ferramenta ativa de aprendizado, utilizando o NotebookLM.

O tema escolhido foi o desenvolvimento backend com Java, SQL e Spring Boot, com foco na construção de APIs REST e resolução de problemas reais.

---

## 🎯 Objetivos

- Consolidar fundamentos de Java e SQL  
- Compreender a estrutura de aplicações com Spring Boot  
- Treinar a análise e correção de erros comuns em backend  
- Utilizar IA para explicar código e sugerir melhorias  
- Criar um material reutilizável para estudos futuros  

---

## 📚 Curadoria de Fontes

As fontes foram selecionadas com foco em confiabilidade e aplicação prática:

- Documentação oficial do Spring Boot  
- Documentação oficial do Java (Oracle)  
- Documentação do MySQL  
- W3Schools (base conceitual)  
- Tutoriais práticos de APIs REST com Spring Boot  

---

## 🧠 Engenharia de Prompts

### 🔹 Prompt 1 – Explicação de código

**Prompt:**
```text
Explique o código abaixo:

public class Calculadora {
    public int somar(int a, int b) {
        return a + b;
    }
}
```

📌 Resultado:
A IA explicou corretamente o funcionamento da classe e do método de soma, indo além do básico ao relacionar o código com o uso em APIs REST. Também introduziu conceitos como Inversão de Controle e Injeção de Dependência no contexto do Spring Boot. Mas a resposta fugiu do escopo inicial, adicionando complexidade desnecessária, misturou conceitos avançados (Spring Boot) sem solicitação explícita o que pode confundir iniciantes que esperam uma explicação básica

📌 Ajuste:
**Prompt:**
```text
Explique o código abaixo como um professor de programação para iniciantes. 
Descreva linha por linha e foque apenas no funcionamento do código, sem incluir frameworks ou conceitos avançados.

public class Calculadora {
    public int somar(int a, int b) {
        return a + b;
    }
}
```

✅ Resultado melhor: A resposta ficou mais objetiva, focada apenas na lógica do código, com explicação clara e sem desvio para conceitos avançados.

### 🔹 Prompt 2 – Identificação de erro em Java
**Prompt:**
```text
Tem algo errado nesse código?

public class UsuarioService {
    public String getNomeUsuario(Usuario usuario) {
        return usuario.getNome().toUpperCase();
    }
}
```

📌 Resultado:
A IA identificou corretamente o risco de NullPointerException, explicando dois cenários possíveis:
- objeto usuario nulo
- usuario.getNome() retornando null

Também sugeriu boas práticas como validação de nulidade e uso de Optional.
Além disso, trouxe contexto de Spring Boot ao recomendar o uso de @Service.

📌 Ajuste:
**Prompt:**
```text
Analise o código Java abaixo e identifique possíveis erros ou comportamentos inesperados. 
Explique a causa raiz do problema e forneça uma correção clara.

public class UsuarioService {
    public String getNomeUsuario(Usuario usuario) {
        return usuario.getNome().toUpperCase();
    }
}
```

✅ Resultado melhor: identifica o NullPointerException com mais consistência, foca na análise técnica e evita respostas vagas.

### 🔹 Prompt 3 – Explicação de Query SQL
**Prompt:**
```text
Explique essa query:

SELECT * FROM pedidos;
```

📌 Resultado:
A IA explicou corretamente a função da query, detalhando os elementos SELECT, * e FROM. A resposta foi tecnicamente correta e alinhada com a linguagem SQL, explicando que a consulta retorna todos os registros da tabela pedidos, mas a explicação é muito básica, não é feita nenhuma menção a boas práticas e não alerta sobre uso inadequado de SELECT *, falta de contexto prático

📌 Ajuste:
**Prompt:**
```text
Explique a query SQL abaixo como se fosse para um iniciante, mas sem simplificar demais. 
Descreva o papel de cada cláusula e forneça um exemplo prático de uso. 
Inclua também possíveis problemas ou más práticas relacionadas a essa consulta.

SELECT * FROM pedidos;
```

✅ Resultado melhor: A resposta ficou mais completa, incluindo explicação detalhada das cláusulas, exemplo prático (uso em sistemas reais) e melhor contextualização

### 🔹 Prompt 4 – Estrutura Spring Boot
**Prompt:**
```text
Explique esse código:

@RestController
@RequestMapping("/usuarios")
public class UsuarioController {

      @GetMapping
      public List<Usuario> listarUsuarios() {
          return new ArrayList<>();
      }
  }
```

📌 Resultado:
A IA explicou corretamente o funcionamento das anotações (@RestController, @RequestMapping, @GetMapping) e o fluxo de requisição HTTP. Também detalhou como o método é executado e como a resposta é retornada ao cliente.

📌 Ajuste:
**Prompt:**
```text
Explique o funcionamento do código Spring Boot abaixo. 
Descreva o papel de cada anotação e como a requisição HTTP é processada. 
Explique também como isso se encaixa na arquitetura de uma API.

@RestController
@RequestMapping("/usuarios")
public class UsuarioController {

    @GetMapping
    public List<Usuario> listarUsuarios() {
        return new ArrayList<>();
    }
}
```

✅ Resultado melhor: A resposta ficou mais completa, com fluxo de requisição HTTP, papel do controller na arquitetura, melhor contextualização de API REST e explicação mais próxima de cenário real.

## ⚠️ Dificuldades e Aprendizados

- Prompts vagos geram respostas superficiais e pouco úteis
- A IA tende a expandir além do escopo e incluir complexidade desnecessária (ex: Spring Boot em explicações simples)
- Contaminação de contexto pode causar respostas incoerentes ou fora do código analisado
- Respostas podem ser corretas, mas incompletas (sem boas práticas ou análise crítica)
- Falta de visão arquitetural nas explicações (ex: ausência de camadas como Service/Repository)
- Conteúdos desestruturados prejudicam a qualidade das respostas

📌 Solução:
- Refinamento de prompts com contexto, nível e objetivo claros
- Restrição explícita de escopo (o que incluir e o que evitar)
- Testes isolados para evitar interferência de contexto
- Solicitação de boas práticas, limitações e cenários reais
- Inclusão de análise arquitetural e sugestões de melhoria
- Uso de código real e organização por tema (Java, SQL, Spring Boot)

## 📘 Resumo

### Java
- Linguagem orientada a objetos
- Uso de classes, métodos e encapsulamento

### SQL
- Manipulação de dados com SELECT, INSERT, UPDATE e DELETE
- Uso de JOIN para relacionar tabelas

### Spring Boot
- Framework para criação de APIs REST
- Uso de @RestController, @Service e @Repository

## 📖 Glossário

- REST: padrão de comunicação entre sistemas
- API: interface de comunicação entre aplicações
- JPA: ferramenta para mapear objetos para banco de dados
- Endpoint: rota de acesso a um recurso

## 🔁 Prompts Reutilizáveis

- Explique esse código Java como um professor para iniciantes  
- Identifique erros neste código e sugira melhorias  
- Explique esse endpoint Spring Boot e seu funcionamento  
- Otimize essa query SQL considerando performance  

## 💼 Aplicação Prática

Este projeto demonstra como a IA pode ser utilizada para:

- Explicar código Java e APIs REST
- Identificar erros e sugerir correções
- Analisar queries SQL e melhorar desempenho
- Avaliar estrutura e arquitetura de aplicações backend

## 🧠 Conclusão

A principal evolução neste projeto foi a mudança de abordagem:

- De um uso passivo da IA como ferramenta de resposta  
- Para um uso ativo como ferramenta de análise, validação e aprendizado  

Isso permitiu desenvolver não apenas conhecimento em backend, mas também pensamento crítico — uma habilidade essencial para o uso eficiente de Inteligência Artificial no desenvolvimento de software.
