# Semáforos
Permite controlar o número de acessos simultâneos a um dado ou recurso

## Métodos da classe Semaphore
* Semaphore(int acessos [, boolean ordem]): construtor; parâmetros definem o número de acessos simultâneos possíveis e se a ordem de liberação de threads em espera será FIFO
* acquire(): solicita acesso a um dado ou recurso, entrando em espera se todos os direitos de acesso estiverem sendo usados
* release(): libera um direito de acesso

![image](https://github.com/user-attachments/assets/0f5e955c-dbbf-4c5d-a9bb-e148dba65800)

# Concorrência na API Java
Algumas classes da API Java controlam a concorrência internamente  thread safe. Ex.: Vector, Hashtable, ...
Outras classes não fazem o controle são thread unsafe, ou seja, não garantem a sua consistência se usadas por várias threads. Estas classes são em geral mais rápidas, pois controle de concorrência reduz o desempenho. Classes thread unsafe devem ser protegidas se forem usadas por mais de uma thread. Ex.: componentes do Swing, LinkedList, ...
Para evitar acesso concorrente a classes thread unsafe, podemos criar novas classes protegidas que as encapsulem

```java
public class SynchronizedLinkedList {
  LinkedList lista = new LinkedList();
  public synchronized void add(Object o) {
    lista.add(o);
  }

  public synchronized Object get(int index) {
    return lista.get(index);
    }
    // idem para os demais métodos de LinkedList
}
```

# Atividade Prática
* Utilizar o repositório com o nome: SD-ControleConcorrenciaJava;
* Baixar e realizar o upload dos arquivos do repositório:  SD-Semaforo;
* Compilar os dois programas .java;
* Executar os dois programas gerando uma log, se executado mais de uma vez não pode sobrescrever;
* Realize o Commit de todos os arquivos para o seu  reportório SD-ControleConcorrenciaJava  juntamente com os prints de todas as execuções;
* Realizar as analises de comparação do código do programa Carro.java e CarroLock.java e incluir o texto da análise no README.md do seu repositório D-ControleConcorrenciaJava. 


📘 README.md — SD-ControleConcorrenciaJava
Controle de Concorrência em Java — Semáforo

Este repositório contém a atividade prática sobre controle de concorrência utilizando threads e Semáforos (Semaphore) na linguagem Java.
O objetivo é comparar o comportamento entre dois programas:

Carro.java → sem controle de concorrência

CarroLock.java → com semáforo garantindo exclusão mútua

Além de compilar, executar e gerar logs, foi realizada uma análise comparativa entre as duas abordagens.

📂 Arquivos do projeto

Carro.java

Carro.class

CarroLock.java

CarroLock.class

Logs de execução:

log-carro-1.txt

log-carro-2.txt

log-carro-3.txt

log-carrolock-1.txt

log-carrolock-2.txt

log-carrolock-3.txt

Prints das execuções

⚙️ Como compilar

No terminal:

javac Carro.java
javac CarroLock.java

▶️ Como executar gerando logs
Carro.java (sem semáforo)
java Carro > log-carro-1.txt
java Carro > log-carro-2.txt
java Carro > log-carro-3.txt

CarroLock.java (com semáforo)
java CarroLock > log-carrolock-1.txt
java CarroLock > log-carrolock-2.txt
java CarroLock > log-carrolock-3.txt


Os logs são numerados para evitar sobrescrita.

🔍 Análise Comparativa — Carro.java x CarroLock.java
🚗 1. Carro.java — Sem controle de concorrência

No código Carro.java, várias threads acessam o mesmo recurso ao mesmo tempo, sem qualquer mecanismo de sincronização.
Consequências observadas nos logs:

Saídas misturadas e desordenadas

Linhas quebradas no meio

Informações intercaladas entre threads

Comportamento inconsistente a cada execução (condição de corrida)

Isso ocorre porque threads concorrem pelo mesmo recurso simultaneamente, causando interferências.

🔒 2. CarroLock.java — Com Semáforo (Semaphore)

Neste código, o acesso ao trecho crítico é protegido com:

sem.acquire();
...
sem.release();


Efeitos observados nos logs:

Execução organizada e previsível

Cada thread entra uma de cada vez no recurso compartilhado

Nenhum dado é sobrescrito ou misturado

Comportamento estável em todas as execuções

O semáforo garante exclusão mútua, evitando condições de corrida.

🆚 3. Principais diferenças
Aspecto	Carro (sem controle)	CarroLock (com semáforo)
Sincronização	❌ Não possui	✔ Usa Semaphore
Ordem de execução	Imprevisível	Organizada
Mistura de saídas	Sim	Não
Condições de corrida	Alta ocorrência	Nenhuma
Segurança	Baixa	Alta
Determinismo	Baixo	Alto
📝 Conclusão

A comparação demonstra claramente que:

Sem controle de concorrência, threads disputam acesso simultâneo e geram resultados imprevisíveis.

Com semáforo, o acesso ao recurso é controlado, garantindo integridade e previsibilidade da execução.

Portanto, o uso correto de semáforos é essencial em programas multithreaded que manipulam recursos compartilhados.