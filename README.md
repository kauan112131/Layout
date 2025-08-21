# Exemplos de Layouts no Android

Este repositório contém exemplos práticos de diferentes tipos de **layouts** no Android Studio, mostrando como organizar elementos na interface e como cada layout funciona em cenários diferentes.

---

## 1. FrameLayout

**Descrição:**  
O `FrameLayout` é o layout mais simples, projetado para conter **um único elemento ou empilhar elementos uns sobre os outros**. Os elementos adicionados são posicionados no canto superior esquerdo por padrão, mas podem ser centralizados usando `android:layout_gravity`.

**Quando usar:**  
- Para telas simples com **um elemento principal**.  
- Para **sobreposição de elementos**, como colocar texto sobre uma imagem.

**Exemplo no projeto:**  
- Tela: `FrameLayoutActivity`  
- Elemento: `TextView` centralizado com o texto *“Exemplo de FrameLayout”*.

---

## 2. LinearLayout

**Descrição:**  
O `LinearLayout` organiza os elementos **em linha vertical ou horizontal**, conforme definido pelo atributo `android:orientation`. Todos os elementos são dispostos sequencialmente.

**Quando usar:**  
- Quando você quer **uma lista simples de botões ou textos** empilhados.  
- Quando a ordem dos elementos importa e você quer controlar facilmente espaçamento e alinhamento.

**Exemplo no projeto:**  
- Tela: `LinearLayoutActivity`  
- Elementos: 5 botões empilhados verticalmente.

---

## 3. RelativeLayout

**Descrição:**  
O `RelativeLayout` permite posicionar elementos **em relação a outros elementos ou ao próprio container**. É útil quando você precisa alinhar um elemento em relação a outro, sem precisar de muitos layouts aninhados.

**Quando usar:**  
- Para criar layouts flexíveis com **alinhamento relativo**, sem depender de LinearLayouts aninhados.  
- Quando você quer que elementos se ajustem dependendo do tamanho da tela.

**Exemplo no projeto:**  
- Tela: `RelativeLayoutActivity`  
- Elemento: `TextView` centralizado usando `android:layout_centerInParent="true"`.

---

## 4. ConstraintLayout

**Descrição:**  
O `ConstraintLayout` é o layout mais poderoso para **interfaces complexas**, permitindo posicionar elementos com **restrições relativas a outros elementos ou à tela**. Ele substitui a necessidade de muitos layouts aninhados.

**Quando usar:**  
- Para layouts **complexos e responsivos**, que precisam se adaptar a diferentes tamanhos de tela.  
- Quando você quer **reduzir a hierarquia de views** e melhorar a performance.

**Exemplo no projeto:**  
- Tela: `ConstraintLayoutActivity`  
- Elemento: `TextView` centralizado com o texto *“Exemplo de ConstraintLayout”*.

---

## 5. RecyclerView

**Descrição:**  
O `RecyclerView` é um layout avançado para exibir listas ou grades de itens de forma **eficiente**, reutilizando views que saem da tela. Ele é usado em conjunto com um **Adapter** para fornecer os dados.

**Quando usar:**  
- Para **listas longas ou dinâmicas**.  
- Para exibir **cards, imagens, ou qualquer elemento repetitivo**.  
- Quando você precisa de **desempenho e scroll suave**, mesmo com muitos itens.

**Exemplo no projeto:**  
- Tela: `RecyclerActivity`  
- Elemento: lista de itens (ainda pode estar vazio, mas a estrutura de RecyclerView está pronta).

---

## Conclusão

Este projeto mostra como cada tipo de layout tem sua finalidade:  
- **FrameLayout**: sobreposição simples.  
- **LinearLayout**: empilhamento vertical ou horizontal.  
- **RelativeLayout**: posicionamento relativo entre elementos.  
- **ConstraintLayout**: layouts complexos e responsivos.  
- **RecyclerView**: listas ou grids eficientes.  

Com esses exemplos, você pode entender melhor **qual layout escolher dependendo da interface que deseja criar**.

---

