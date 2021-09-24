## Lista doblemente enzlada
Esta estructura de datos consiste en una serie de nodos doblemente enlazados, donde cada uno de ellos posee la informacion pertinente para un correcto funcionamiento del programa final.
En el caso de este juego, fue necesaria la implementacion de esta lista para la creacion de la matriz, por tanto, cada uno de los nodos pertenecientes a dicha lista y matriz, posee un objeto tipo "Block".

```c++
class LinkedList {
private:
    Node *head;
    Node *tail;
    int len;

public:
    /**
     * @brief Class constructor, getters and setters
     */
    LinkedList() {
        this->head = nullptr;
        this->tail = nullptr;
        this->len = 0;
    }

    Node *getHead() {
        return head;
    }

    Node *getTail() {
        return tail;
    }

    int getLen() {
        return this->len;
    }

    /**
     * @brief Function to check if list is empty.
     * @return Returns true if empty and false if there is at least one element.
     */
    bool isEmpty() {
        if (this->len == 0) {
            return true;
        } else {
            return false;
        }
    }

    /**
     * @brief Function to check if there is an element in the list with the given parameters.
     * @param posX
     * @param posY
     * @return Returns true if could find the element, false if not.
     */
    bool isElement(int posX, int posY) {
        if (!isEmpty()) {
            bool flag = false;
            Node *aux = this->head;
            while (aux != nullptr) {
                if (aux->getBlock()->getPosX() == posX and aux->getBlock()->getPosY() == posY) {
                    flag = true;
                    break;
                } else {
                    aux = aux->getNext();
                }
            }
            return flag;
        } else {
            cerr << "Couldn't find the element, the list is empty.";
        }
    }

    /**
     * @brief Function to get and specific element, based on the given parameters.
     * @param posX
     * @param posY
     * @return Returns the requested element.
     */
    Node *getElement(int posX, int posY) {
        if (!isEmpty()) {
            Node *aux = this->head;
            while (aux != nullptr) {
                if (aux->getBlock()->getPosX() == posX and aux->getBlock()->getPosY() == posY) {
                    return aux;
                } else {
                    aux = aux->getNext();
                }
            }
        } else {
            cerr << "Couldn't find the element, the list is empty.";
        }
    }

    /**
     * @brief Function to add a new element on the list.
     * @param block
     */
    void addElement(Block *block) {
        Node *element = new Node(block);
        if (this->head == nullptr) {
            this->head = element;
            this->tail = element;
        } else {
            element->setPrev(this->tail);
            this->tail->setNext(element);
            this->tail = element;
        }
        this->len++;
    }

    /**
     * @brief Function that changes the type of an specific element to 0, emulating a delete function.
     * @param posX
     * @param posY
     */
    void deleteElement(int posX, int posY) {
        if (isElement(posX, posY)) {
            Node *element = getElement(posX, posY);
            element->getBlock()->setType(0);
        } else {
            cerr << "Couldn't find the element.";
        }
    }

    /**
     * @brief Function to get a random element of the list.
     * @return Returns the element chosen.
     */
    Node *getRandom() {
        srand(time(NULL));
        int chosen = rand() % this->len;
        Node *aux = this->head;
        for (int i = 0; i < chosen; i++) {
            aux = aux->getNext();
        }
        return aux;
    }

    /**
     * @brief Function that prints the list.
     */
    void printList() {
        if (!isEmpty()) {
            Node *aux = this->head;
            while (aux != nullptr) {
                cout << "Element: (X: " << to_string(aux->getBlock()->getPosX()) << ", Y: "
                     << to_string(aux->getBlock()->getPosY()) << ", Type: " << to_string(aux->getBlock()->getType())
                     << ", Resistance: " << to_string(aux->getBlock()->getResistance()) << ")   ";
                aux = aux->getNext();
            }
        } else {
            cerr << "The list is empty.";
        }
    }
};
```

***

## Matriz
Esta estructura de datos consiste en una lista de listas, que utiliza la lista doblemente enlazada anteriormente mencionada con el fin de crear una estructura de datos en dos dimensiones. En el caso de este proyecto, fue necesario implementar esta estructura de datos con el fin de generar los bloques que se dibujan en la seccion superior de la interfaz de juego.
```c++
class Matrix {
private:
    MatrixNode *head;
    MatrixNode *tail;
    int len;
public:
    /**
     * @brief Class constructor, getters and setters.
     */
    Matrix() {
        head = nullptr;
        tail = nullptr;
        len = 0;
    }

    MatrixNode *getHead() const {
        return head;
    }

    MatrixNode *getTail() {
        return tail;
    }

    int getLen() {
        return len;
    }

    /**
     * @brief function to check if list is empty.
     * @return returns true if empty and false if there is at least one element.
     */
    bool isEmpty() {
        if (this->len == 0) {
            return true;
        } else {
            return false;
        }
    }

    /**
     * @brief Function that adds a row (new element in the main list)
     */
    void addRow() {
        MatrixNode *element = new MatrixNode(new LinkedList());
        if (isEmpty()) {
            this->head = element;
            this->tail = element;
        } else {
            element->setPrev(this->tail);
            this->tail->setNext(element);
            this->tail = element;
        }
        this->len++;
    }

    /**
     * @brief Function that adds a new element in an specific row.
     * @param row
     * @param posX
     * @param posY
     * @param type
     */
    void addElement(int row, int posX, int posY, int type) {
        if (row <= this->len) {
            MatrixNode *aux = this->head;
            for (int i = 1; i < row; i++) {
                aux = aux->getNext();
            }
            aux->getLinkedlist()->addElement(new Block(posX, posY, type));
        } else {
            cerr << "Out of index, impossible adding the element.";
        }
    }

    /**
     * @brief Function to check if there is an element in the list with the given parameters.
     * @param posX
     * @param posY
     * @return Returns true if could find the element, false if not.
     */
    bool isElement(int posX, int posY) {
        MatrixNode *aux = this->head;
        while (aux != nullptr) {
            if (aux->getLinkedlist()->isElement(posX, posY)) {
                return true;
            } else {
                aux = aux->getNext();
            }
        }
        return false;
    }

    /**
     * @brief Function to get and specific element, based on the given parameters.
     * @param posX
     * @param posY
     * @return Returns the requested element.
     */
    MatrixNode *getElement(int posX, int posY) {
        if (isElement(posX, posY)) {
            MatrixNode *aux = this->head;
            while (aux != nullptr) {
                if (aux->getLinkedlist()->isElement(posX, posY)) {
                    return aux;
                } else {
                    aux = aux->getNext();
                }
            }
        } else {
            cerr << "Couldn't find the element.";
        }
    }

    /**
     * @brief Function to change the type of an specific element to 0, emulating a delete function.
     * @param posX
     * @param posY
     */
    void deleteElement(int posX, int posY) {
        MatrixNode *aux = getElement(posX, posY);
        aux->getLinkedlist()->deleteElement(posX, posY);
    }

    /**
     * @brief Function to get a random element of the list.
     * @return Returns the element chosen.
     */
    void printMatrix() {
        MatrixNode *aux = this->head;
        while (aux != nullptr) {
            cout << "Row: [   ";
            aux->getLinkedlist()->printList();
            cout << " ]\n";
            aux = aux->getNext();
        }
    }
};
```