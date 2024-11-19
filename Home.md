# CuidaBemApp Wiki

## Front-end

### Arquitetura do Sistema

#### Estrutura Geral
O *CuidaBemApp* segue uma arquitetura baseada em componentes, facilitando a reutilização e a manutenção do código. A aplicação possui as seguintes telas e componentes principais:

- **SignUpScreen**: Tela de cadastro.
- **LoginScreen**: Tela de login.
- **HomeScreen**: Tela principal.

#### Componentes
- **InputComponent**: Componente reutilizável para campos de entrada de texto.

![Screenshot_20241118_124126_Expo Go](https://github.com/user-attachments/assets/02978368-8c9a-4e05-8217-5e920ded14e5)

- **FooterNavigation**: Componente reutilizável para barra de Navegação.

![Screenshot_20241118_124646_Expo Go](https://github.com/user-attachments/assets/9cc592e0-7f24-4b77-a8c5-71ee0d17d65a)

- **Card**: Componente reutilizável para os cards na tela Home e tela de Perfil.

![Screenshot_20241118_133519_Expo Go](https://github.com/user-attachments/assets/9fe97bef-c8ce-4a10-8a8b-7cbd5f84bd0a)

- **PrimaryButton**: Componente reutilizável para botão.

![Screenshot_20241118_124340_Expo Go](https://github.com/user-attachments/assets/7bdeca92-2e39-439e-8b7c-fbdac06bd7a9)


#### Bibliotecas Utilizadas

- **react-native-maps**: Biblioteca para exibição e manipulação de mapas no aplicativo.

- **expo-location**: Utilizada para acessar informações de localização do dispositivo.

- **@react-navigation/native**: Biblioteca principal para navegação entre telas no React Native.

- **@react-navigation/native-stack**: Implementa a navegação em pilha (stack navigation).

- **expo-image-picker**: Permite selecionar imagens da galeria ou capturar novas com a câmera.

- **@expo/vector-icons**: Fornece ícones personalizados para uso no aplicativo.

- **react-native-dropdown-picker**: Biblioteca para criar menus suspensos (drop-down menus).

- **@react-native-community/datetimepicker**: Permite a seleção de datas e horários de forma nativa.

- **react-native-push-notification**: Gerencia notificações push no aplicativo.

- **expo-notifications**: Utilizada para lidar com notificações locais e push no ambiente Expo.

- **@react-native-async-storage/async-storage**: Biblioteca para armazenamento de dados no dispositivo de forma persistente.


#### Tecnologias, Ferramentas e Frameworks
- **React Native**: Framework para desenvolvimento mobile.
- **JavaScript**: Linguagem de programação utilizada.
- **Node.js (v20.16.0)**: Ambiente de execução para desenvolvimento.
- **Git e GitHub**: Controle de versão e repositório.
- **Editor de Código**: VS Code.
- **Emulador**: Expo Go (para simulação em dispositivos móveis).

---

### API e integração 

- **Validação de Dados:**
 Antes de realizar a integração, verifica-se se os campos obrigatórios estão preenchidos, garantindo a integridade das informações enviadas.

- **Método de Comunicação:**

Utilização do fetch, método nativo do JavaScript, para realizar requisições HTTP.

Configuração do método HTTP (POST), cabeçalhos (Content-Type: application/json) e corpo da requisição no formato JSON.


- **Envio de Dados:**

Os dados são enviados à API utilizando o corpo da requisição (body), convertidos para o formato JSON através de JSON.stringify.


- **Tratamento da Resposta:**

Respostas bem-sucedidas são identificadas pela propriedade response.ok.

Os dados retornados da API são extraídos e manipulados no formato JSON.


- **Persistência:**

Utilização do AsyncStorage para armazenar informações retornadas pela API, como tokens de autenticação.


- **Fluxo Geral:**

A integração é encapsulada em uma função assíncrona que utiliza try-catch para tratar erros de forma eficiente durante o processo.

---

### Instalação e Configuração

#### Pré-requisitos
- **Node.js** instalado na versão 20.16.0.
- **Gerenciador de pacotes** (npm ou yarn).
- **Emulador Android/iOS** ou dispositivo físico.


#### Passos para Instalação
1. Clone o repositório:
   ```bash
   git clone https://github.com/Maducdornelles/CuidaBem.git

2. Acesse a pasta do projeto:
   ```bash
    cd CuidaBem
3. Instale as dependências:
      ```bash
       npm install


