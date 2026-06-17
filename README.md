# Projeto Java BD - Cadastro de Produtos

Um aplicativo Java para gerenciamento de cadastro de produtos em banco de dados MySQL, utilizando Maven como gerenciador de dependências e conexão via JDBC através de um container Docker.

## 📋 Descrição

Este projeto implementa um sistema de cadastro de produtos que permite:
- **Criar** novos produtos no banco de dados
- **Ler** dados dos produtos cadastrados
- **Atualizar** informações de produtos existentes
- **Deletar** produtos do cadastro

## 🏗️ Estrutura do Produto

Cada produto é composto pelos seguintes atributos:

| Atributo | Tipo | Descrição |
|----------|------|-----------|
| **id** | `Integer` | Identificador único do produto (Chave Primária) |
| **nome** | `String` | Nome do produto |
| **preço** | `Double` | Valor unitário do produto |
| **quantidade** | `Integer` | Quantidade em estoque |

## 🛠️ Requisitos

- **Java 25** (Local)
- **Maven 3.6+**
- **MySQL 8.0+** (via Docker)
- **Docker** (para executar o container MySQL)

## 🚀 Começando

### 1. Clone o Repositório

```bash
git clone https://github.com/Jana3083/projeto-java-bd.git
cd projeto-java-bd
```

### 2. Inicie o Container Docker com MySQL

Certifique-se de que o Docker está instalado e em execução, então crie e inicie um container MySQL:

```bash
docker run --name mysql-produtos \
  -e MYSQL_ROOT_PASSWORD=root \
  -e MYSQL_DATABASE=produtos_db \
  -p 3306:3306 \
  -d mysql:8.0
```

**Parâmetros:**
- `--name mysql-produtos`: Nome do container
- `MYSQL_ROOT_PASSWORD=root`: Senha do usuário root
- `MYSQL_DATABASE=produtos_db`: Nome do banco de dados
- `-p 3306:3306`: Mapeia a porta 3306 do container para a máquina local
- `mysql:8.0`: Imagem do MySQL versão 8.0

### 3. Configure o Banco de Dados

Acesse o container MySQL e crie a tabela de produtos:

```bash
docker exec -it mysql-produtos mysql -u root -proot -e "
USE produtos_db;
CREATE TABLE produtos (
  id INT AUTO_INCREMENT PRIMARY KEY,
  nome VARCHAR(255) NOT NULL,
  preco DECIMAL(10, 2) NOT NULL,
  quantidade INT NOT NULL
);
"
```

### 4. Configure a Conexão JDBC

Edite o arquivo de configuração `src/main/resources/conexao.properties` (crie se não existir):

```properties
db.url=jdbc:mysql://localhost:3306/produtos_db
db.user=root
db.password=root
db.driver=com.mysql.cj.jdbc.Driver
```

### 5. Compile e Execute

```bash
# Compilar o projeto
mvn clean compile

# Empacotar como JAR
mvn package

# Executar a aplicação
mvn exec:java -Dexec.mainClass="seu.pacote.Principal"
```

## 📦 Dependências Maven

O projeto utiliza as seguintes dependências (adicione ao seu `pom.xml`):

```xml
<!-- MySQL Connector Java -->
<dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-java</artifactId>
    <version>8.0.33</version>
</dependency>

<!-- JUnit para testes -->
<dependency>
    <groupId>junit</groupId>
    <artifactId>junit</artifactId>
    <version>4.13.2</version>
    <scope>test</scope>
</dependency>
```

## 💻 Exemplo de Uso

### Conectando ao Banco de Dados

```java
import java.sql.Connection;
import java.sql.DriverManager;

public class ConexaoDB {
    public static Connection conectar() {
        try {
            Class.forName("com.mysql.cj.jdbc.Driver");
            return DriverManager.getConnection(
                "jdbc:mysql://localhost:3306/produtos_db",
                "root",
                "root"
            );
        } catch (Exception e) {
            e.printStackTrace();
            return null;
        }
    }
}
```

### Criando um Produto

```java
import java.sql.Connection;
import java.sql.PreparedStatement;

public class Produto {
    private int id;
    private String nome;
    private double preco;
    private int quantidade;

    // Construtor, getters e setters...

    public void salvar() {
        String sql = "INSERT INTO produtos (nome, preco, quantidade) VALUES (?, ?, ?)";
        try (Connection con = ConexaoDB.conectar();
             PreparedStatement pstmt = con.prepareStatement(sql)) {
            pstmt.setString(1, this.nome);
            pstmt.setDouble(2, this.preco);
            pstmt.setInt(3, this.quantidade);
            pstmt.executeUpdate();
            System.out.println("Produto salvo com sucesso!");
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

## 🔧 Gerenciando o Container Docker

```bash
# Parar o container
docker stop mysql-produtos

# Iniciar o container novamente
docker start mysql-produtos

# Remover o container (cuidado: dados serão perdidos)
docker rm mysql-produtos

# Visualizar logs do container
docker logs mysql-produtos
```

## 📁 Estrutura do Projeto

```
projeto-java-bd/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── seu/pacote/
│   │   │       ├── Principal.java
│   │   │       ├── Produto.java
│   │   │       └── ConexaoDB.java
│   │   └── resources/
│   │       └── conexao.properties
│   └── test/
│       └── java/
├── pom.xml
└── README.md
```

## 🐛 Resolução de Problemas

### Conexão Recusada
- Verifique se o container Docker está em execução: `docker ps`
- Confirme se a porta 3306 não está sendo usada por outro serviço

### Driver JDBC não encontrado
- Certifique-se de que a dependência MySQL Connector está no `pom.xml`
- Execute `mvn clean install` para baixar as dependências

### Banco de dados não existe
- Verifique se a tabela `produtos` foi criada corretamente
- Consulte os logs do container: `docker logs mysql-produtos`

## 📝 Licença

Este projeto é de uso livre e pode ser modificado conforme necessário.

## 👤 Autor

**Jana3083**

---

**Última atualização:** Junho de 2026
