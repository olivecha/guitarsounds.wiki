# Instructions d'instalation

Les étapes suivantes permettent d'installer le package guitarsounds et d'en faire l'utilisation dans l'interface Jupyter Notebook

Commencez par télécharger le navigateur Anaconda [lien](https://www.anaconda.com/products/distribution).

<img width="1200" alt="Screen Shot 2022-05-22 at 9 18 26 PM" src="https://user-images.githubusercontent.com/78630053/169726111-d80cde25-3630-4cb6-87ac-f487bafa4898.png">

Installez le navigateur Anaconda sur votre ordinateur, un tutoriel est disponible : ([Tutorial](https://docs.anaconda.com/anaconda/install/windows/))

Une fois le navigateur Anaconda installé, le package guitarsounds doit être installé à son tour. Sans trop entrer dans les détails de distribution de packages python, le package guitarsounds ne fait pas partie de l'index des packages d'Anaconda et doit être installé avec le package manager PIP, le [Package Installer for Python](https://pypi.org/project/guitarsounds/). Afin d'installer un package provenant de PIP dans l'environnement Anaconda, le prompt Anaconda doit être utilisé, un guide d'utilisateur existe pour cet outil [Anaconda Prompt](https://docs.anaconda.com/anaconda/user-guide/getting-started/#open-prompt-win). L'Anaconda Prompt est lancé à partir de l'application Anaconda Navigator installée précédemment : 

![win-anaconda-prompt2](https://user-images.githubusercontent.com/78630053/169728612-585f5116-38f4-4642-a1b4-185c702b0151.png)

Ensuite, guitarsounds s'installe simplement en tapant la commande suivante dans le promt et en appuyant sur entrée : 

```
pip install guitarsounds
```
Une fois l'installation de guitarsounds terminée, le package peut être utilisé dans l'environnement Jupyter Notebook. Celui-ci est aussi lancé à partir de l'application Anaconda Navigator : 

![nav-defaults](https://user-images.githubusercontent.com/78630053/169730350-13be0b3e-6851-416c-843d-cbf564ef82b1.png)

Une fois l'application Jupyter Notebook lancée, naviguez vers le dossier dans lequel vous voulez travailler et créez un nouveau Notebook : 

<img width="1200" alt="Screen Shot 2022-06-02 at 9 12 01 PM" src="https://user-images.githubusercontent.com/78630053/171768085-c7b3b9e6-3ec9-4c71-b7da-27235a7b3a7a.png">

L'interface graphique de guitarsounds peut être lancée en écrivant le code suivant dans une cellule :

```
import guitarsounds
interface = guitarsounds.Interface()
```
Appuyez ensuite sur shift-entrée afin d'exécuter le code dans la cellule et lancer l'interface graphique de guitarounds :

<img width="1088" alt="Capture d’écran, le 2021-08-29 à 19 01 28" src="https://user-images.githubusercontent.com/78630053/131268136-75835d93-5247-4193-bfc0-e23230adfe79.png">

Pour aller plus loin, vous pouvez apprendre l'interface de programmation de guitarsouds, voir le Notebook tutoriel et la [documentation](https://olivecha.github.io/guitarsounds/).
