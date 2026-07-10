# Bot-de-Discord
# Este es mi primer bot creado para Discord.

# Primero tenemos el main.py
from discord.ext import commands
import discord
import random
import os
from dotenv import load_dotenv
from bot_logic import gen_pass

# Cargar variables del archivo .env
load_dotenv()
token = os.getenv("TOKEN")

# Permisos del bot
intents = discord.Intents.default()
intents.message_content = True

# Crear bot con prefijo $
bot = commands.Bot(command_prefix='$', intents=intents)

# Evento: cuando el bot se conecta
@bot.event
async def on_ready():
    print(f'Mi bot {bot.user} ta readyy')

# Comando simple de saludo
@bot.command()
async def hola(ctx):
    embed = discord.Embed(
        title="Saludo",
        description="Que pasaaa?"
    )
    await ctx.send(embed=embed)

# Comando saludo con mensaje del usuario
@bot.command()
async def saludo(ctx, *, mensaje: str):
    mensaje = mensaje.lower().strip()

    if 'hola como estas' in mensaje:
        await ctx.send('Todo bien y tu?')
    elif 'wena po hermano' in mensaje:
        await ctx.send('Bien bien y tu?')
    elif 'hola' in mensaje:
        await ctx.send('Holaaa 😎')
    else:
        await ctx.send('Chau cuidate')

# Comando para generar contraseña
# Ejemplos:
# $password -> normal de 10 caracteres
# $password 15 -> normal de 15 caracteres
# $password 12 segura -> con símbolos
# $password 8 numeros -> solo números
# $password 6 letras -> solo letras
@bot.command()
async def password(ctx, largo: int = 10, tipo: str = "normal"):
    tipo = tipo.lower()

    if largo < 4 or largo > 30:
        await ctx.send('El largo de la contraseña debe estar entre 4 y 30 caracteres.')
        return

    tipos_validos = ["normal", "segura", "numeros", "letras"]
    if tipo not in tipos_validos:
        await ctx.send("Tipo inválido. Usa: `normal`, `segura`, `numeros` o `letras`.")
        return

    contraseña = gen_pass(largo, tipo)

    embed = discord.Embed(
        title="Contraseña generada",
        description=f"Tu contraseña es:\n`{contraseña}`"
    )
    embed.add_field(name="Tipo", value=tipo.capitalize(), inline=True)
    embed.add_field(name="Largo", value=str(largo), inline=True)

    await ctx.send(embed=embed)

# Comando de ayuda / lista de comandos
@bot.command()
async def comandos(ctx):
    embed = discord.Embed(
        title="📖 Lista de comandos del bot",
        description="Estos son los comandos disponibles:"
    )

    embed.add_field(
        name="👋 Saludos",
        value=(
            "`$hola` → saludo simple\n"
            "`$saludo <mensaje>` → responde según el mensaje enviado"
        ),
        inline=False
    )

    embed.add_field(
        name="🔐 Contraseñas",
        value=(
            "`$password` → genera una contraseña normal de 10 caracteres\n"
            "`$password <n>` → genera una contraseña normal de n caracteres\n"
            "`$password <n> segura` → letras, números y símbolos\n"
            "`$password <n> numeros` → solo números\n"
            "`$password <n> letras` → solo letras"
        ),
        inline=False
    )

    embed.add_field(
        name="🎮 Diversión",
        value=(
            "`$ping` → comprueba si el bot está activo\n"
            "`$dado` → lanza un dado del 1 al 6\n"
            "`$moneda` → lanza una moneda (cara o sello)"
        ),
        inline=False
    )

    await ctx.send(embed=embed)

# Comando para comprobar si el bot está funcionando
@bot.command()
async def ping(ctx):
    await ctx.send("Pong 🏓")

# Comando para lanzar un dado
@bot.command()
async def dado(ctx):
    numero = random.randint(1, 6)
    await ctx.send(f'Salió el número **{numero}** 🎲')

# Comando para lanzar una moneda
@bot.command()
async def moneda(ctx):
    resultado = random.choice(["Cara", "Sello"])
    await ctx.send(f'Resultado: **{resultado}** 🪙')

# Ejecutar bot
bot.run(token)

# Luego, bot_logic.py
import random
import string

def gen_pass(length, tipo="normal"):
    if tipo == "segura":
        characters = string.ascii_letters + string.digits + string.punctuation
    elif tipo == "numeros":
        characters = string.digits
    elif tipo == "letras":
        characters = string.ascii_letters
    else:  # normal
        characters = string.ascii_letters + string.digits

    password = ""
    for i in range(length):
        password += random.choice(characters)

    return password

  # Y por ultimo, .env
  TOKEN= tu token here
  
# Mejore mi bot usando ejemplos de discord.py vistos en el documento. Implemente un comando de ayuda un poco mas completo para mostrar al usuario todos los comandos disponibles y como usarlos.
# Ademas, amplie el comando de generacion de contraseñas para permitir distintos tipos de contraseña: normal, segura, solo numeros y solo letras.
