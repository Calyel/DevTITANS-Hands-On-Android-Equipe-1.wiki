foi implementada a função de validação do login

Crie uma função no ViewModel que verifica as credenciais no momento que o botão "Enviar" é apertado
`fun checkCredentials(login: String, password: String): Boolean {
        return login == preferencesState.login && password == preferencesState.password
    }`
<img width="800" height="300" alt="função_autenticacao" src="https://github.com/user-attachments/assets/e2fc994f-bd52-409f-8b3e-c885df1041db" />


Exiba um Toast com a mensagem "Login/Senha invalidos" caso as credenciais não estejam certas
<img width="600" height="800" alt="Screenshot_20260824_131658" src="https://github.com/user-attachments/assets/7aab4539-9313-4a13-a577-81b084318e2e" />

Chame a função de navegação para a tela caso as credenciais estejam certas
`composable<Screen.Login>{
            Login_screen(
                navigateToSettings = { appState.navController.navigate(Screen.Preferences) },
                navigateToList = { appState.navController.navigate(Screen.List) }
            )
        }`


<img width="600" height="300" alt="nagecao_para_lista" src="https://github.com/user-attachments/assets/c994e3eb-cd5c-466e-bc5c-6815b20f384b" />
