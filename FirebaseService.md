# FirebaseService

Este é um service muito simples que tem possui as seguintes finalidades: realizar a configuração inicial do Firebase SDK para acessar o banco de dados e uma função para simplificar o processo de criarmos nossas referências para os nós do firebase.

## Configuração do Firebase SDK

Mesmo com a utilização do AngularFire, precisamos configurar nosso projeto para podermos acessar o nosso banco de dados remoto. Deste modo é necessário prover as credenciais do banco e invocar o método: 

```javascript 
firebase.initializeApp(firebaseConfig);
```

Após a configuração inicial do firebase, devemos pegar a referencia para o nó raiz do nosso banco de dados (lembre-se os dados dentro do firebase são organizados como uma grande árvore JSON) e isso é feito aqui:

```javascript 
const rootRef  = firebase.database().ref();
```

Por fim, temos a única função deste service: `_getReferenceWithPath`. Ela é responsável por nos retornar uma referência para um nó do nosso banco de dados. Tal referência será utilizada pelo AngularFire ou pela Firebase Web SDK para acessar os dados de tal nó. Sua estrutura básica é:

```javascript
function _getReferenceWithPath(path) {
  return rootRef.child(path);
}
```