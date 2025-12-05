# Mini-projeto Animalec - Desenvolvimento Full Stack (MEVN)

### Link repositório:
https://github.com/Filramos/MiniProj2

Este repositório contém o desenvolvimento das Tarefas 3.2 (Front-end) e 3.3 (Back-end) do projeto Animalec. O projeto base foi expandido com novas entidades, correções de bugs e melhorias significativas de interface e responsividade.

## 🚀 Funcionalidades e Melhorias Implementadas

Para além da replicação do projeto base, foram desenvolvidas as seguintes funcionalidades:

### 1. Novas Entidades (Back-end & Front-end)
Foram criadas duas novas secções completas (CRUD - Create, Read, Update, Delete) acessíveis através do painel de administração:
* **Experts:** Gestão de especialistas/veterinários associados.
* **Sponsors:** Gestão de patrocinadores e parceiros.

### 2. UI/UX e Design
* **Correções Mobile:** Ajuste do layout para dispositivos móveis, com foco na correção do posicionamento do Logótipo e do Menu de navegação.
* **Refatorização CSS:** Limpeza e correção de má utilização de classes e estilos CSS que afetavam a visualização no projeto original.
* **Navegação:** Correção do bug na navegação para a página de "Contactos", que se encontrava mal configurada.

---

## 📦 Instalação e Configuração

Para executar este projeto localmente, siga os passos abaixo rigorosamente, garantindo que o **MongoDB** está a correr.

### 1. Configuração da Base de Dados (CRÍTICO)
O projeto requer uma estrutura de base de dados atualizada para suportar as novas entidades (Experts/Sponsors).
* Localize a pasta **`/bd-corrigida`** na raiz deste repositório.
* Utilize o **Studio 3T** (ou MongoDB Compass) para importar esta base de dados para o seu servidor local (sugere-se o nome `test` ou `animalec`).
* *Nota: Sem este passo, as novas funcionalidades darão erro ao tentar aceder a tabelas inexistentes.*

### 2. Back-end (API)
Abra um terminal na pasta `Back-end`:

```bash
cd Back-end
npm install
npm start