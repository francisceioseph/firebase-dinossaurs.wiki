#Introdução

Este service encapsula todos os serviços de manipulação de registros de dinossauros no Firebase. Neste service há exemplos que utilizam tanto a Firebase Web SDK quanto o AngularFire.

Ele também depende do firebaseService e da biblioteca do AngularFire, por isso os inserimos na nossa lista de módulos dependentes e os injetamos no service.

```javascript
angular.module('services.dinossaurs', ['services.firebase', 'firebase'])
  .factory('dinossaursService', DinossaursService);

DinossaursService.$inject = ['firebaseService', '$firebaseArray'];

function DinossaursService(firebaseService, $firebaseArray) {
  ...
}
```

##findAllDinossaurs
Carrega todos os dinossauros presente no nó `dinossauros` do banco de dados utilizando a Firebase Web SDK.
Ela retorna uma promise que pode ser utilizada para acessar esses dados.

### Exemplo
```javascript
let dinossaurs = [];

dinossaursService.findAllDinossaurs()
  .then(dinossaursSnap => {
    dinossaursSnap.forEach(dinossaurSnap => {
     dinossaurs.push(dinossaurSnap.val());
    });
    $scope.$apply(); 
  })
  .catch(error => console.warn(error));
```

##findDinossaurByKey
Carrega um dinossauro do banco de dados utilizando o identificador do dinossauro no banco. Como o nó dinossauro é um grande array cujos objetos são inseridos via `push`, tal identificador será uma _Firebase Push Key_.

### Exemplo
```javascript

let dinossaur_id = '-Kb_Vcy8Onr7y2yXnUle';
let myDino = null;

dinossaursService.findDinossaurByKey(dinossaur_id)
  .then(dinossaurSnapshot => myDino = dinossaurSnap.val());
  .catch(error => console.warn(error));
```

##findDinossaursByHeight
Encontra os dinossauros cuja altura seja igual a uma dada altura.

###Exemplo
```javascript

let dinossaurs = [];

dinossaursService.findDinossaursByHeight(50)
  .then(dinossaursSnap => {
    dinossaursSnap.forEach(dinossaurSnap => {
     dinossaurs.push(dinossaurSnap.val());
    });
    $scope.$apply(); 
  })
  .catch(error => console.warn(error));
```

##findDinossaursWithHeightBetween
Encontra os dinossauros cuja altura estejam entre um valor mínimo e máximo.

###Exemplo
```javascript

dinossaursService.findDinossaursWithHeightBetween(20, 100)
  .then(dinossaursSnap => {
    dinossaursSnap.forEach(dinossaurSnap => {
     console.log(dinossaurSnap.val().nome);
    });
  })
  .catch(error => console.warn(error));
```

##createDinossaurWithName
Cria um novo dinossauro no banco de dados mediante o fornecimento da `dinossaur_id` e de um objeto contendo as informações do dinossauro.
**warning**: caso seja fornecida uma `dinossaur_id` existente, ele sobreescreverá os dados presentes em `dinossauros/dinossaur_id`.

###Exemplo

```javascript

let newDino = {
  nome: 'Luan',
  altura: 20,
  comprimento: 80
};

dinossaursService.createDinossaurWithName('dino_08', newDino)
  .then(() => console.log('Dinossauro Criado!!!')
  .catch(error => console.warn('Erro ao criar dinossauro'));

```

##updateDinossaurWithName
Atualiza as informações de um dado dinossauro utilizando a sua `dinossaur_id` e um objeto contendo os campos do registro que devem ser atualizados.
Caso seja fornecido um campo que inexiste, ele será criado. Campos não informados permanecem intocados.

###Exemplo:
```javascript

let dinoToUpdate = {
  nome: 'Alister'
};

dinossaursService.updateDinossaurWithName('dino_08', newDino)
  .then(() => console.log('Dinossauro Atualizado!!!')
  .catch(error => console.warn('Erro ao atualizar dinossauro'));

```

##deleteDinossaurWithName
Elimina o registro de um dinossauro no banco de dados utilizando uma `dinossaur_id`.

###Exemplo:
```javascript

dinossaursService.deleteDinossaurWithName('dino_08')
  .then(() => console.log('Dinossauro Removido!!!')
  .catch(error => console.warn('Erro ao remover dinossauro'));

```

##findAllDinossaursWithAngularFire

Esta função carrega todos os dinossauros presentes no nó dinossauros utilizando o serviço `$firebaseArray` do AngularFire.

##Exemplo:
```javascript

$scope.dinossaurs = dinossaursService.findAllDinossaursWithAngularFire();
```

Pode ser utilizado no HTML da seguinte maneira:

```HTML

<ion-list>
  <ion-item collection-repeat="dinossaur in dinossaurs | orderBy: 'nome'" item-width="100%">
    <strong>{{dinossaur.nome}}</strong><br>
    <label>Altura: {{dinossaur.altura}}m</label><br>
    <label>Comprimento: {{dinossaur.comprimento}}m</label>        
  </ion-item>
</ion-list>

```

##createDinossaurWithAngularFire
Cria um novo dinossauro dentro do nó `dinossauros` utilizando o serviço `$firebaseArray`.

###Exemplo:
```javascript

let dinossaur = {
  nome: 'Luan',
  altura: 20,
  comprimento: 80
};

dinossaursService.createDinossaurWithAngularFire(dinossaur)
  .then(addedDinossaurRef => console.log('Dinossauro criado!!!'))
  .catch(error => console.warn(error));
````
