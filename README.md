# Cantina Project 0
_The Master Project_

`!Important;`
### Utilização do Git e versionamento
**_Leia_**

Para iniciar o projeto, clone o repositório, lógico. <br>
Ok, a partir daí, todas as branchs existentes no Github estarão no teu pc, mas como vou cria-las ainda e talvez tu já tenha clonado o repositório, depois é só dar um `git pull` que tá de boa. <br>
Enfim, vamos lá. 

#### Comandos básicos

Esse é um commit pelo terminal.
```git
git add .
git commit -m "Mensagem do commit"
```

Só que aí ele só tá na tua máquina. Para tacar ele no Github tem que dar um:
```git
git push
```
_Isso é a mesma coisa de clicar 'commit' e depois 'Sync changes' no VS Code_<br>

Beleza, mas antes de sequer mexer no projeto, dê sempre um desse para atualizar seu projeto local (trazer atualizações que outro fez):
```git
git pull
```
<br><br>
Esses foram os comandos básicos. Agora o filho vai chorar e a mãe não vai ver. Vamos mexer com branches.

#### Branch

Ok, mas o que é uma branch?<br>
--> Uma versão do seu código que não afeta a outras.<br><br>

Para ver todas as branches no seu repositório local:
```git
git branch
```
_kkkkkk. Provavelmente só vai aparecer a main mesmo. Isso porque você não usou mais nenhuma._<br>

Para ver todas as branches do repositório remoto:
```git
git branch -r
```

Se você quer mudar para uma delas (a sua, por exemplo) dê um:
```git
git switch <Aqui é o nome da branch>

ex.:
git switch dev-estevao-o-mior
```
<br><br>

### Codando na sua Branch
Você faz seu código normalmente na sua branch, ou seja, faz commits normalmente e aperta em sync (ou pelo terminal, se preferir) e faz `git pull` regularmente (se bem que cada um vai mexer na tua branch, né).
<br><br>
Ok, terminei meu código e é para passar para a **branch main**. Então você tem que abrir um _merge request_, ou seja, uma requisição para mesclar o teu codigo com o da branch main.
<br>
Vamos fazer isso pelo próprio Github pois é melhor, eu acho.
<br><br>
No repositório do Github, vá no menu:
> Pull Requests

Então clique em:
> Add Pull Request

Aí, vai ter umas caixas de seleção de branchs que vocês tem que deixar assim:<br>
`base: <branch que receberá a atualização>` => `compare: <branch que tem o teu código>`
<br><br>
Aí o ideal é alguém ver se deu alguma incoerencia (erro, tipo duas alterações no mesmo lugar) e, se tiver, resolver. Quando você cria essa pull request no git, até tem um espaço para comentários e tudo mais.

## É isso guys
