# =========================
# Password Command Skript
# =========================

# CHANGE YOUR PASSWORD HERE
set {secret.password} to "mypassword123"

# MAIN COMMAND
command /secret <text>:
    trigger:
        # Correct password
        if arg-1 is {secret.password}:
            send "&aAccess granted!"

            # 🔽 PUT WHAT YOU WANT TO HAPPEN HERE 🔽
            give player diamond
        else:
            send "&cWrong password!"

# HIDE PASSWORD FROM CHAT
on command:
    if command is "/secret":
        cancel event
