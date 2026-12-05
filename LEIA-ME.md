# Central de Entregas e Encomendas — GitHub + Firebase

O GitHub guarda o código, publica o site (GitHub Pages) e pode gerar o APK (GitHub Actions).
Os dados e o login ficam no Firebase (gratuito).

## Parte 1 — Firebase (uma vez só)
1. https://console.firebase.google.com → Adicionar projeto.
2. Authentication → Método de login → **E-mail/senha** → Ativar.
3. Firestore Database → Criar (modo de produção, região southamerica-east1) → aba **Regras** → cole o arquivo
   `firestore.rules` deste pacote → Publicar.
4. Visão geral → ícone **</>** → registre o app Web → copie o `firebaseConfig`.
5. Abra `web/index.html`, procure `window.FIREBASE_CONFIG` e troque apiKey, authDomain, projectId e appId.
6. Primeiro administrador: Authentication → Usuários → Adicionar usuário (e-mail e senha) → copie o **UID**.
   Firestore → Iniciar coleção `users` → documento com ID = UID → campos `name` (texto), `email` (texto),
   `role` (texto) = `admin`, `active` (booleano) = true.

## Parte 2 — GitHub
1. Crie uma conta em https://github.com e um repositório novo (**Private** ou Public), ex.: `encomendas`.
2. **Add file → Upload files** e envie TODO o conteúdo desta pasta (inclusive a pasta `.github`).
   Se a pasta `.github` não subir pelo navegador: **Add file → Create new file**, digite
   `.github/workflows/site.yml` e cole o conteúdo do arquivo (repita para `apk.yml`).
3. Settings → Pages → em **Source** escolha **GitHub Actions**.
4. Aba **Actions** → "Publicar site" → Run workflow. Em 1 a 2 minutos o endereço aparece em
   Settings → Pages (algo como `https://SEU-USUARIO.github.io/encomendas/`).
   Obs.: Pages em repositório privado exige plano pago do GitHub; no gratuito use repositório Public
   (o código fica visível, mas os dados ficam protegidos pelo login e pelas regras do Firebase).
5. Firebase → Authentication → Configurações → **Domínios autorizados** → adicione `SEU-USUARIO.github.io`.
6. Abra o endereço no Chrome do tablet → ⋮ → **Instalar app**.

## Parte 3 — APK (opcional)
Actions → **Gerar APK** → Run workflow. Ao terminar (uns 5 a 10 minutos), abra a execução e baixe o
arquivo **encomendas-apk** (contém `app-debug.apk`). No Android: abra o APK e permita "fontes desconhecidas".
Para o APK usar o login, adicione também `localhost` nos Domínios autorizados do Firebase.
Se o leitor de QR pela câmera não abrir no APK, use o app instalado pelo Chrome (Parte 2, passo 6) ou digite o código.

## Atualizar depois
Edite `web/index.html` no GitHub e salve: o site é publicado de novo sozinho.
