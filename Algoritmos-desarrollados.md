## Generacion de matriz
Para la generacion de la matriz se implemento un algoritmo que genera una matriz vacia, a la cual se le agregan filas paulatinamente, cada vez que se inserta una nueva fila esta es llenada de bloques (Block), con un tipo especifico segun la altura de la fila, ademas, a cada fila se le agregan una cantidad determinada de bloques sorpresa, internos y de profundidad. Cabe resaltar que la generacion de la matriz es aleatoria para cada vez que inicia el juego.

```c++
     /**
     * @brief generates matrix based on given quantities.
     */
    void generateMatrix() {
        int internBlocksperRow = 1;
        int surpriseBlocksperRow = 2;
        int y = 100;
        for (int i = 1; i <= 6; i++) {
            matrix.addRow();
            if (i == 1 or i == 2) {
                for (int j = 1; j <= 14; j++) {
                    matrix.addElement(i, (j * 100), y, 3);
                }
                for(int j = 0; j < surpriseBlocksperRow; j++){
                    Node *aux = matrix.getTail()->getLinkedlist()->getRandom();
                    if(aux->getBlock()->getType() == 3){
                        aux->getBlock()->setType(4);
                    }else{
                        j--;
                    }
                }
                for(int j = 0; j < internBlocksperRow; j++){
                    Node *aux = matrix.getTail()->getLinkedlist()->getRandom();
                    if(aux->getBlock()->getType() == 3){
                        aux->getBlock()->setType(5);
                    }else{
                        j--;
                    }
                }
                y += 50;
            } else if (i == 3 or i == 4) {
                for (int j = 1; j <= 14; j++) {
                    matrix.addElement(i, (j * 100), y, 2);
                }

                for(int j = 0; j < surpriseBlocksperRow; j++){
                    Node *aux = matrix.getTail()->getLinkedlist()->getRandom();
                    if(aux->getBlock()->getType() == 2){
                        aux->getBlock()->setType(4);
                    }else{
                        j--;
                    }
                }
                for(int j = 0; j < internBlocksperRow; j++){
                    Node *aux = matrix.getTail()->getLinkedlist()->getRandom();
                    if(aux->getBlock()->getType() == 2){
                        aux->getBlock()->setType(5);
                    }else{
                        j--;
                    }
                }
                y += 50;
            } else {
                for (int j = 1; j <= 14; j++) {
                    matrix.addElement(i, (j * 100), y, 1);
                }
                matrix.getTail()->getLinkedlist()->getHead()->getBlock()->setType(6);
                matrix.getTail()->getLinkedlist()->getTail()->getBlock()->setType(6);
                for(int j = 0; j < surpriseBlocksperRow; j++){
                    Node *aux = matrix.getTail()->getLinkedlist()->getRandom();
                    if(aux->getBlock()->getType() == 1){
                        aux->getBlock()->setType(4);
                    }else{
                        j--;
                    }
                }
                if(i == 5){
                    for(int j = 0; j < internBlocksperRow; j++){
                        Node *aux = matrix.getTail()->getLinkedlist()->getRandom();
                        if(aux->getBlock()->getType() == 1){
                            aux->getBlock()->setType(5);
                        }else{
                            j--;
                        }
                    }
                }
                y += 50;
            }
        }
    }
```

***