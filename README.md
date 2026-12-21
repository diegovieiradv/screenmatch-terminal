# ScreenMatch no terminal

Exercício da Alura para consultar séries na OMDb e praticar consumo HTTP, leitura de JSON e processamento de coleções em Java. Esta versão roda no terminal: não tem interface web, rotas REST nem banco de dados.

## O que faz

1. Pede o título de uma série e consulta sua ficha na OMDb.
2. Busca as temporadas informadas pela API e lista os títulos dos episódios.
3. Exclui notas `N/A` da listagem das cinco maiores avaliações, ordenadas pelo texto da nota na versão atual.
4. Procura o primeiro episódio cujo título contém o trecho digitado, sem diferenciar maiúsculas de minúsculas, e informa a temporada.

Os cálculos de média por temporada e os filtros por data estão comentados. Embora o prompt mencione filmes, o fluxo depende de temporadas e foi estruturado para séries.

## Tecnologias e execução

Java 17, Spring Boot 3.5.8 (`CommandLineRunner`), Maven Wrapper, `HttpClient` e Jackson. O ponto de entrada é [ScreenmatchApplication.java](src/main/java/br/com/alura/screenmatch/ScreenmatchApplication.java).

Em um ambiente de estudo com JDK 17, integração OMDb configurada com credencial própria e acesso à internet:

```bash
./mvnw spring-boot:run
```

No Windows, use `mvnw.cmd spring-boot:run`. A configuração atual da OMDb fica no código; não reutilize credenciais versionadas. Para experimentar o fluxo, digite uma série que tenha temporadas e, depois, um trecho de um episódio.

Para comparar com a evolução do exercício, veja a [API com persistência](https://github.com/diegovieiradv/project-java-screenmatch-com-jpa).
