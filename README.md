# Gustavo-glaser-
Novo meu projeto import time
import random
from playsound import playsound  # Biblioteca para tocar músicas e sons

# Programação da rádio Glaser HITS
programacao = {
    "00:00-05:00": "Chill HITS",
    "05:00-07:00": "Café da manhã animado",
    "07:00-09:00": "X-MIX",
    "09:00-12:00": "BR 101",
    "12:00-14:00": "Pop & Dance",
    "14:00-18:00": "Glaser HITS",
    "18:00-20:00": "Happy HITS",
    "20:00-00:00": "Momento HITS"
}

# Playlists de músicas (adicione os caminhos corretos dos arquivos)
musicas = {
    "Chill HITS": ["chill1.mp3", "chill2.mp3", "chill3.mp3"],
    "Café da manhã animado": ["cafe1.mp3", "cafe2.mp3", "cafe3.mp3"],
    "X-MIX": ["xmix1.mp3", "xmix2.mp3", "xmix3.mp3"],
    "BR 101": ["br101_1.mp3", "br101_2.mp3", "br101_3.mp3"],
    "Pop & Dance": ["pop1.mp3", "pop2.mp3", "pop3.mp3"],
    "Glaser HITS": ["hit1.mp3", "hit2.mp3", "hit3.mp3"],
    "Happy HITS": ["happy1.mp3", "happy2.mp3", "happy3.mp3"],
    "Momento HITS": ["top1.mp3", "top2.mp3", "top3.mp3"]
}

# Vinhetas, drops e propagandas
vinhetas = ["vinheta1.mp3", "vinheta2.mp3"]
drops = ["drop1.mp3", "drop2.mp3"]
propagandas = ["propaganda1.mp3", "propaganda2.mp3"]
chamadas_programas = ["chamada1.mp3", "chamada2.mp3"]

# Função para tocar vinheta, música, drop, chamada ou propaganda
def tocar_arquivo(arquivo, descricao):
    print(f"Tocando {descricao}: {arquivo}")
    playsound(arquivo)

# Função principal para tocar cada bloco
def tocar_bloco(bloco):
    print(f"\n=== Bloco atual: {bloco} ===")

    # Vinheta inicial do bloco
    tocar_arquivo(random.choice(vinhetas), "vinheta")

    # Tocar músicas do bloco
    for musica in musicas[bloco]:
        tocar_arquivo(musica, "música")
        
        # Drop aleatório
        if random.random() < 0.3:
            tocar_arquivo(random.choice(drops), "drop")
        
        # Chamada de programa aleatória
        if random.random() < 0.2:
            tocar_arquivo(random.choice(chamadas_programas), "chamada de programa")
        
        # Propaganda aleatória
        if random.random() < 0.1:
            tocar_arquivo(random.choice(propagandas), "propaganda")
        
        time.sleep(1)  # Intervalo entre músicas

# Escolher bloco de acordo com o horário
def escolher_bloco():
    hora = int(time.strftime("%H"))
    if 0 <= hora < 5:
        return "Chill HITS"
    elif 5 <= hora < 7:
        return "Café da manhã animado"
    elif 7 <= hora < 9:
        return "X-MIX"
    elif 9 <= hora < 12:
        return "BR 101"
    elif 12 <= hora < 14:
        return "Pop & Dance"
    elif 14 <= hora < 18:
        return "Glaser HITS"
    elif 18 <= hora < 20:
        return "Happy HITS"
    else:
        return "Momento HITS"

# Loop principal da rádio
while True:
    bloco = escolher_bloco()
    tocar_bloco(bloco)
    
