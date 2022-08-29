## **Gerenciamento de Feiras API**

API desenvolvida em .net 6, para o gerenciamento de feiras na cidade de São Paulo.

### **Banco de dados**
>O banco de dados utilizado foi o SQL Server, com o uso do Entity Framework Core e do Migrations para criação do banco e da tabela de Feiras.

> Dentro da folder "Data => Scripts" há um script SQL para a importação dos dados dos arquivos "DEINFO_AB_FEIRASLIVRES_XXXX", do tipo ".csv", para o banco de dados. 

> Para a execução do script, substitua o caminho que esta após o _FROM_.

> ![image](https://user-images.githubusercontent.com/111317841/187227182-7d87b4e3-41a2-4aa9-83f0-f61b0b34bdf2.png)


### **Métodos da API**
> * **_CreateEdit_**
>> É o método de criação de edição de feiras, que recebe um objeto do tipo Feira, que tem como campos obrigatórios para o cadastro o Distrito, Regiao5, Nome_feira e o Bairro.
>> Se o valor do campo Id for igual a "0", a API irá entender que é um novo registro. Caso seja enviado um valor válido de Id, será feita a edição dos dados daquela feira. 

> * **_GetList_**
>> É o método de busca de lista com filtro dos campos obrigatórios (Distrito, Regiao5, Nome_feira e Bairro), no qual nenhum dos campos é obrigatório e, caso não seja enviado nenhum filtro, a API irá retornar uma lista com todas as feiras cadastradas no banco de dados. 

> * **_Delete_**
>> É o método de exclusão de feiras pelo Id da feira. 

### **Logs**
> Todos os logs da API são gravados na pasta Logs, arquivo "logsAAAAmmdd.txt".

> É gerado um arquivo de log diário, com entradas básicas de acordo com o processo de cada método ou erros.

> Todos os erros estão sendo tratados e retornados para o usuário, com exceção do erro genérico "Erro interno da API." onde a Exception não é enviada para o usuário, mas é gravada no arquivo de log para analise técnica.

### * **_Executando_**

> * _Banco de dados_
>> para a criação do banco de dados, utilizando o console da aplicação, execute o comando "dotnet ef database update"

>> Obs: para o uso das ferramentas do ef, basta instalar o Entity Framework Core Tools, de acordo com o links a seguir https://docs.microsoft.com/en-us/ef/core/cli/dotnet.

> * Executar a Solution
>> A aplicação está utilizando o swagger para facilitar a visualização e os testes.

>>![image](https://user-images.githubusercontent.com/111317841/187238980-25a52582-b487-4940-bef0-c25d47f6d9ee.png)

>> Como é mostrado na imagem acima, você tem acesso ao esquema do objeto Feira e acesso a todos os métodos da API, inclusive a possibilidade de efetuar os testes.
