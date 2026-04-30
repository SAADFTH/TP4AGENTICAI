Projet LangGraph – Agentic RAG Chatbot
Objectif

Ce projet a pour objectif de mettre en œuvre les concepts fondamentaux de LangGraph à travers deux parties :

Partie 1 : Concepts de base de LangGraph

Implémentation des notions fondamentales de LangGraph en suivant la démo vidéo :

https://www.youtube.com/watch?v=RVUyZ9yVthk

Objectifs :

Comprendre les graphes d’exécution
Manipuler les nodes
Définir les edges
Gérer les états
Exécuter un workflow simple
Partie 2 : Développement d’un chatbot Agentic RAG

Développement d’un chatbot intelligent basé sur :

LangGraph
RAG (Retrieval Augmented Generation)
ChromaDB
OpenAI Embeddings

Vidéo support :

https://www.youtube.com/watch?v=LTVHV8JLY8E

Objectifs :

Charger et indexer un PDF
Construire un système de retrieval
Créer un agent outillé
Tester avec LangGraph Studio
Développer une interface web avec Streamlit
Architecture du projet
Utilisateur
   ↓
Interface Streamlit
   ↓
LangGraph Agent
   ↓
Decision Node
   ├── Retriever Tool
   ├── Company Tool
   └── LLM
   ↓
Réponse finale
Technologies utilisées
Python 3.11+
LangGraph
LangChain
Chroma
OpenAI API
Streamlit
tiktoken
dotenv
Installation
1. Cloner le projet
git clone https://github.com/votre-repo/langgraph-rag-chatbot.git
cd langgraph-rag-chatbot
2. Créer un environnement virtuel
python -m venv venv

Activation :

Windows
venv\Scripts\activate
Linux / Mac
source venv/bin/activate
3. Installer les dépendances
pip install langchain
pip install langgraph
pip install langchain-openai
pip install langchain-community
pip install chromadb
pip install streamlit
pip install python-dotenv
pip install pypdf
pip install tiktoken
Configuration

Créer un fichier .env

OPENAI_API_KEY=votre_cle_api

⚠️ Ne jamais publier la clé API sur GitHub.

Structure du projet
project/
│
├── app.py
├── graph.py
├── rag_agent.py
├── streamlit_app.py
├── data/
│   └── CV FETTAH Saad.pdf
├── .env
└── README.md
Partie 1 : Concepts de base LangGraph
Création d’un graphe simple

Concepts utilisés :

State

Représente l’état partagé entre les nodes.

Nodes

Fonctions exécutées dans le graphe.

Edges

Transitions entre nodes.

Conditional Edges

Permettent le routage dynamique.

Exemple de workflow
Start
  ↓
Analyse Question
  ↓
Décision
 ├── Recherche
 └── Réponse directe
  ↓
End
Partie 2 : Chatbot Agentic RAG
Chargement du document

Le chatbot charge le CV :

loader = PyPDFLoader("CV FETTAH Saad.pdf")
Découpage du document

Utilisation de RecursiveCharacterTextSplitter :

splitter = RecursiveCharacterTextSplitter.from_tiktoken_encoder(
    encoding_name=tokennizer.name,
    chunk_size=300,
    chunk_overlap=20
)
Génération des embeddings
embedding_model = OpenAIEmbeddings()
Création de la base vectorielle
vector_store = Chroma.from_documents(
    documents=chunks,
    embedding=embedding_model,
    collection_name="cv_data_collection"
)
Retriever

Le retriever permet de récupérer les passages pertinents.

retriever = vector_store.as_retriever(kwargs={"k": 10})
Tools utilisés
Tool 1 : retriever_tool

Recherche d’informations sur le candidat.

Permet d’obtenir :

Nom
Diplômes
Expériences
Compétences
Tool 2 : get_company_infos

Retourne des informations sur une entreprise :

Nom
Domaine
Chiffre d’affaires

Exemple :

get_company_infos("Microsoft")

Retour :

{
  "company_name": "Microsoft",
  "domain": "IT",
  "turnover": 120870000
}
Création de l’agent
my_agent = create_agent(
    model=llm,
    tools=[retriever_tool, get_company_infos],
    system_prompt="Répond à la question de l'utilisateur en utilisant les tools fournis",
)
Tests
Exemple 1

Question :

Quels sont les diplômes du candidat ?

Réponse attendue :

Liste des diplômes trouvés dans le PDF.

Exemple 2

Question :

Quelle expérience possède le candidat en IA ?
Exemple 3

Question :

Donne des informations sur Microsoft
Test avec LangGraph Studio

Lancer :

langgraph dev

Ouvrir ensuite :

http://localhost:8123

Dans LangGraph Studio :

Visualiser les nodes
Observer les transitions
Déboguer l’agent
Vérifier l’utilisation des tools
Interface Streamlit
Lancement
streamlit run streamlit_app.py
Interface utilisateur

L’application permet :

Poser des questions
Interroger le CV
Obtenir des réponses contextualisées
Visualiser les réponses de l’agent
Exemple de code Streamlit
import streamlit as st

st.title("Agentic RAG Chatbot")

question = st.text_input("Posez votre question")

if question:
    response = my_agent.invoke({
        "messages": [HumanMessage(question)]
    })

    st.write(response["messages"][-1].content)
Résultats attendus

Le chatbot doit être capable de :

✅ Répondre à partir du PDF
✅ Utiliser le retrieval
✅ Utiliser les tools
✅ Être visualisable dans LangGraph Studio
✅ Être accessible via Streamlit

Compétences acquises

À travers ce projet, nous apprenons :

Les bases de LangGraph
La construction d’un agent RAG
L’utilisation d’une base vectorielle
Le debugging avec LangGraph Studio
Le déploiement d’une interface web
Conclusion

Ce projet démontre comment concevoir un chatbot Agentic RAG moderne combinant :

Orchestration avec LangGraph
Mémoire documentaire
Outils personnalisés
Interface conversationnelle
