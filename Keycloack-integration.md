Kroki do zintegrowania React z Keycloak w TypeScript:

1. **Utwórz nową aplikację React z TypeScript:**
   Jeśli jeszcze nie masz utworzonej aplikacji React z TypeScript, możesz to zrobić za pomocą narzędzia Create React App z flagą `--template typescript`.

   ```bash
   npx create-react-app moja-aplikacja --template typescript
   cd moja-aplikacja
   ```

2. **Zainstaluj bibliotekę `keycloak-js`**

   ```bash
   npm install keycloak-js
   ```

3. **Konfiguracja Keycloak:**
   Utwórz plik konfiguracyjny Keycloak, który zawiera informacje o Twojej instancji Keycloak, takie jak `clientId`, `realm`, `url`, itp. Przykładowy plik konfiguracyjny może wyglądać tak:

   ```javascript
   const keycloakConfig = {
     url: 'URL_DO_KEYCLOAK',
     realm: 'NAZWA_REALMU',
     clientId: 'NAZWA_CLIENTA',
   };

   export default keycloakConfig;
   ```

4. **Stwórz komponent autentykacji:**
   Możesz stworzyć komponent, który obsłuży logowanie i wylogowanie użytkownika przy użyciu Keycloak. Możesz użyć hooka `useKeycloak` z biblioteki `keycloak-js`.

   ```tsx
   // AuthComponent.tsx
   import React from 'react';
   import { useKeycloak } from '@react-keycloak/web';

   const AuthComponent: React.FC = () => {
     const { keycloak, initialized } = useKeycloak();

     if (!initialized) {
       return <div>Trwa inicjalizacja...</div>;
     }

     if (keycloak.authenticated) {
       return (
         <div>
           <p>Użytkownik jest zalogowany</p>
           <button onClick={() => keycloak.logout()}>Wyloguj</button>
         </div>
       );
     } else {
       return (
         <div>
           <p>Użytkownik nie jest zalogowany</p>
           <button onClick={() => keycloak.login()}>Zaloguj</button>
         </div>
       );
     }
   };

   export default AuthComponent;
   ```

5. **Integruj komponent autentykacji w aplikacji:**
   Dodaj komponent autentykacji do swojej aplikacji tam, gdzie chcesz umożliwić użytkownikowi logowanie i wylogowanie.

   ```tsx
   // App.tsx
   import React from 'react';
   import { ReactKeycloakProvider } from '@react-keycloak/web';
   import keycloakConfig from './keycloakConfig';
   import AuthComponent from './AuthComponent';

   function App() {
     return (
       <ReactKeycloakProvider authClient={keycloak} initConfig={keycloakConfig}>
         <div className="App">
           <AuthComponent />
           {/* Inne komponenty Twojej aplikacji */}
         </div>
       </ReactKeycloakProvider>
     );
   }

   export default App;
   ```

6. **Inicjalizacja Keycloak:**
   Dodaj inicjalizację Keycloak w pliku `index.tsx` lub innym pliku, który jest punktem wejścia do Twojej aplikacji.

   ```tsx
   // index.tsx
   import React from 'react';
   import ReactDOM from 'react-dom';
   import App from './App';
   import keycloak from 'keycloak-js';

   const initKeycloak = async () => {
     const { keycloak } = await import('@react-keycloak/web');
     keycloak.init({ onLoad: 'check-sso' });
   };

   initKeycloak().then(() => {
     ReactDOM.render(
       <React.StrictMode>
         <App />
       </React.StrictMode>,
       document.getElementById('root')
     );
   });
   ```

7. **Dostosuj ustawienia Keycloak:**
   Skonfiguruj Keycloak zgodnie z wymaganiami Twojej aplikacji, na przykład dostosuj zakres dostępu, grupy, role itp.

8. **Testuj i rozwijaj:**
   Teraz Twoja aplikacja React z TypeScript jest zintegrowana z Keycloak do autentykacji. Możesz teraz przetestować ją, dostosować do swoich potrzeb i rozwijać dalej.

Powyższy przewodnik pomaga zintegrować React z Keycloak w TypeScript. Pamiętaj, że Keycloak ma wiele zaawansowanych funkcji, więc możesz dostosować go do swoich potrzeb autentykacji i zarządzania tożsamościami w aplikacji.