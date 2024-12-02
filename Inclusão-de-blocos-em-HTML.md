# Explicação

## Estrutura do Projeto Base

![image](https://github.com/user-attachments/assets/eca0b323-c721-4bd9-9788-4c5ab3dd69a2)

A imagem acima mostra a estrutura base utilizada no projeto, onde temos as seguintes estruturas principais:

* static
* templates
* app.py

### static

A pasta static, contém uma pasta chamada styles, onde contém o arquivo **styles.css**:

![image](https://github.com/user-attachments/assets/4ec810d6-d7aa-48fb-a821-bf6fb168610e)

Como mostrado na imagem acima, o css do arquivo contém apenas um simples *reset css*. No body, encontramos um método simples para a centralização de uma div.

### templates

Em templates é possível encontrar 3 arquivos, porém o principal para a explicação da estrutura é o index.html:

![image](https://github.com/user-attachments/assets/33135db4-eb59-4392-be30-fe346ed9d376)

Na imagem, existe apenas uma estrutura HTML básica com apenas algumas mudanças, a existência de uma tag `<link>` que está direcionando para o nosso arquivo styles.css e uma tag `<h1>` que contém apenas o título centralizado do nosso html

### app.py

O arquivo app.py é nosso arquivo principal, que inicia nossa aplicação Flask:

![image](https://github.com/user-attachments/assets/83254937-3167-4f51-a607-7c18c4c36606)

Neste caso temos apenas duas rotas, uma que carrega a nosso template *index.html* e outra que carrega a nossa segundo template chamada teste que será detalhada mais para frente.

## Uso prático

Agora que entendemos toda a estrutura do projeto, imagine a seguinte situação: você precisa criar um novo template HTML que, coincidentemente, também terá um título centralizado. Embora seja possível centralizar novamente uma div do zero, por que não reutilizar a centralização que já foi configurada anteriormente? Isso economiza tempo e esforço, além de promover consistência no projeto.

### Criando a estrutura a ser replicada

Para fazer isso, foi criado o arquivo *head.html*:

![image](https://github.com/user-attachments/assets/657e80e5-2c5f-440b-86fe-0a4dccd02f81)

Neste arquivo teremos apenas a tag *head* utilizada no *index.html*, que será replicada em outros templates html.

### Importando o head em outro template

Para fazer isso é muito simples, basta utilizar a seguinte estrutura: {% include 'nome_do_arquivo.html'%}. Com isso nosso arquivo teste.html ficará assim:

![image](https://github.com/user-attachments/assets/e3a656bb-17ea-406d-aec0-db7a3f0b49b2)

# Conclusão

Com isto feito, teremos os seguintes resultados:

* index.html:
![image](https://github.com/user-attachments/assets/5b041905-d1ee-494b-a1ed-df58b7881d0a)

* teste.html:
![image](https://github.com/user-attachments/assets/0798f961-ca7b-4efc-a930-66a2146f5fab)


