# Guide: Configuring Homebrew in a Multi-User macOS Environment

Since Homebrew is designed for single-user environments, managing it across multiple accounts can cause permission conflicts. This guide uses a dedicated `admin` account and `sudo` aliases to securely and cleanly manage Homebrew for all users on a single Mac.
## 1. Brew management account

First, create a new administrator account that will own and manage `homebrew`. For this guide, we will assume the account is named `admin`.

Log into the `admin` account, save the following script as `brew_setup_admin.zsh`, and run it. This script will install Homebrew, add it to the admin's PATH, and safely configure the system to allow standard users to run brew without needing the administrator's password every time.

### Installing Xcode tools and brew
Copy and run the following script within the `admin` account (could be as `brew_setup_admin.zsh`):

```bash
#!/usr/bin/env zsh

# Get current admin username
ADMIN_ACCOUNT=$(whoami)

# Detect architecture to set the correct Homebrew path (Apple Silicon vs Intel)
BREW_PATH=$([[ $(uname -m) == "arm64" ]] && echo "/opt/homebrew/bin/brew" || echo "/usr/local/bin/brew")

echo "🚀 Iniciando configuración de la Cuenta Administradora ($ADMIN_ACCOUNT)..."

# Ask for the administrator password upfront to prevent the script from pausing later
echo "🔑 Es posible que se solicite tu contraseña de administrador para la instalación:"
sudo -v

# 1. Install Homebrew
if ! command -v brew &> /dev/null; then
    echo "🍺 Descargando e instalando Homebrew globalmente..."
    /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
    
    # Add Homebrew to PATH using the dynamic path
    echo "⚙️ Configurando el PATH en .zprofile..."
    echo "eval \"\$($BREW_PATH shellenv)\"" >> ~/.zprofile
    eval "$($BREW_PATH shellenv)"
else
    echo "✅ Homebrew ya se encuentra instalado en el sistema."
fi

# 2. Configure sudoers to allow other users to run brew without a password
echo "🔐 Configurando permisos en sudoers para el resto de los usuarios..."

# 2.1. Create a secure temporary file
TEMP_FILE=$(mktemp)

# 2.2. Write our rule into the temporary file
echo "%staff ALL=($ADMIN_ACCOUNT) NOPASSWD: $BREW_PATH" > "$TEMP_FILE"

# 2.3. Visudo requires strict permissions to even run the check
chmod 0440 "$TEMP_FILE"

# 2.4. Use visudo to check the syntax of ONLY our temporary file (-c for check, -f for file)
if sudo visudo -c -f "$TEMP_FILE"; then
    echo "✅ Chequeo de sintaxis ha pasado! Aplicando la configuración de Homebrew en sudoers de forma segura..."
    
    # Move the verified file to the live directory
    sudo mv "$TEMP_FILE" /private/etc/sudoers.d/homebrew
    
    # Ensure it is owned by the root user and group (mandatory for macOS)
    sudo chown root:wheel /private/etc/sudoers.d/homebrew
    
    echo "✅ Permisos de sudoers configurados exitosamente."

	echo "🎉 ¡Configuración global terminada! Ya puedes cerrar sesión en esta cuenta."
else
    echo "❌ ERROR: Chequeo de sintaxis ha fallado! La regla para sudoers no se ha aplicado"
    echo "Checa las variables \$ADMIN_ACCOUNT y \$BREW_PATH."
    echo "\$ADMIN_ACCOUNT: $ADMIN_ACCOUNT"
    echo "\$BREW_PATH: $BREW_PATH"
    
    # Delete the broken temp file so it doesn't clutter your system
    rm -f "$TEMP_FILE"
fi
```
## 2. Brew linking in user accounts

Log out of the `admin` account and log into each user account that needs access to Homebrew.

Save the following script as `brew_setup_user.zsh` and run it. This script sets up the user's PATH so they can use the software installed by Homebrew, and creates an alias so any `brew` command they run is automatically routed through the `admin` account.

```bash
#!/usr/bin/env zsh

# Important: Ensure this matches the actual admin account name created in Step 1
ADMIN_ACCOUNT="admin"

# Detect architecture to set the correct Homebrew path
BREW_PATH=$([[ $(uname -m) == "arm64" ]] && echo "/opt/homebrew/bin/brew" || echo "/usr/local/bin/brew")

echo "🚀 Configurando el laboratorio para el usuario: $(whoami)"

# 1. Configure PATH in .zprofile (Apple's standard for zsh)
if ! grep -q "$BREW_PATH shellenv" ~/.zprofile 2>/dev/null; then
    echo "🔗 Conectando las herramientas globales..."
    echo "eval \"\$($BREW_PATH shellenv)\"" >> ~/.zprofile
else
    echo "✅ El PATH global ya estaba configurado."
fi

# 2. Set alias for brew in .zshrc
if ! grep -q "alias brew=" ~/.zshrc 2>/dev/null; then
    echo "✨ Creando el alias de instalación..."
    echo "\n# Alias to use brew as the admin account" >> ~/.zshrc
    echo "alias brew='sudo -Hu $ADMIN_ACCOUNT $BREW_PATH'" >> ~/.zshrc
else
    echo "✅ El alias de Homebrew ya estaba configurado."
fi

echo "🎉 ¡Listo el entorno de $(whoami)!"
echo "ℹ️ Por favor, cierra esta ventana de la terminal y abre una nueva"
```

