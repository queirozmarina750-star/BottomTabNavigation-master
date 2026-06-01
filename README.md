# My React Native App

Este é um aplicativo React Native criado com Expo, usando o template "blank" e a navegação com `react-navigation/bottom-tabs`.

## Passo a passo da criação do App

### 1. Criar o projeto React Native com Expo

Para criar um novo projeto React Native com Expo, utilize o seguinte comando no seu terminal:

```bash
npx create-expo-app my-react-native-app --template blank
```

### 2. Instalar as dependências do React Navigation

Após a criação do projeto, navegue até o diretório do projeto e instale as dependências necessárias para o React Navigation:

```bash
cd my-react-native-app
npm install @react-navigation/native @react-navigation/bottom-tabs react-native-screens react-native-safe-area-context
```

### 3. Instalar as dependências para a Web

Para que o aplicativo possa ser executado em um navegador web, instale as seguintes dependências:

```bash
npm install react-native-web react-dom @expo/metro-runtime
```

### 4. Criar a estrutura de pastas

Dentro do projeto, crie a seguinte estrutura de pastas para organizar as telas e a navegação:

```
my-react-native-app/
├── src/
│   ├── navigation/
│   └── screens/
...
```

### 5. Criar as Telas

Dentro da pasta `src/screens`, crie os arquivos para as telas `HomeScreen.js` e `SettingsScreen.js`.

**`src/screens/HomeScreen.js`**
```javascript
import React from 'react';
import { View, Text, StyleSheet } from 'react-native';

export default function HomeScreen() {
  return (
    <View style={styles.container}>
      <Text>Home Screen</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
  },
});
```

**`src/screens/SettingsScreen.js`**
```javascript
import React from 'react';
import { View, Text, StyleSheet } from 'react-native';

export default function SettingsScreen() {
  return (
    <View style={styles.container}>
      <Text>Settings Screen</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
  },
});
```

### 6. Criar o Navegador de Abas

Dentro da pasta `src/navigation`, crie o arquivo `TabNavigator.js` para configurar a navegação de abas.

**`src/navigation/TabNavigator.js`**
```javascript
import React from 'react';
import { createBottomTabNavigator } from '@react-navigation/bottom-tabs';
import HomeScreen from '../screens/HomeScreen';
import SettingsScreen from '../screens/SettingsScreen';

const Tab = createBottomTabNavigator();

export default function TabNavigator() {
  return (
    <Tab.Navigator>
      <Tab.Screen name="Home" component={HomeScreen} />
      <Tab.Screen name="Settings" component={SettingsScreen} />
    </Tab.Navigator>
  );
}
```

### 7. Atualizar o `App.js`

Modifique o arquivo `App.js` na raiz do projeto para utilizar o `TabNavigator` dentro de um `NavigationContainer`.

**`App.js`**
```javascript
import React from 'react';
import { NavigationContainer } from '@react-navigation/native';
import TabNavigator from './src/navigation/TabNavigator';

export default function App() {
  return (
    <NavigationContainer>
      <TabNavigator />
    </NavigationContainer>
  );
}
```

### 8. Executar o Aplicativo

Para executar o aplicativo, utilize um dos seguintes comandos:

- **Para Android:**
  ```bash
  npm run android
  ```

- **Para iOS:** (Requer macOS)
  ```bash
  npm run ios
  ```

- **Para Web:**
  ```bash
  npm run web
  ```
