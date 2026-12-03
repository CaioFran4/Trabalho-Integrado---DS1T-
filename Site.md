repositório / https://github.com/M3di0cr3/Projeto-integrado-site

site / https://m3di0cr3.github.io/Projeto-integrado-site/


📋 GUIA COMPLETO — PROJETO LA PASTA DELIVERY (SERVIDOR + CLIENTES)


1. CONEXÃO FÍSICA DOS CABOS (MODO SWITCH)

• Porta WAN (azul/diferente) do roteador: Deixar VAZIA.
• Portas LAN (amarelas/iguais) do roteador:
	• LAN 1: Cabo da rede do SENAI
	• LAN 2: Cabo do PC Servidor
	• LAN 3: Cabo do PC Cliente
• VirtualBox (em todas as VMs, Servidor e Clientes):
	• Configurações > Rede > Adaptador 1 > Conectado a: Placa em Modo Bridge
	• Nome: Selecionar a placa de rede física cabeada (ex: Ethernet 2 / placa PCIe real — não usar VirtualBox Host-Only).

2. CONFIGURAÇÃO DO SERVIDOR (VM DEBIAN 13)

A. Descobrir IP da VM Servidor:
bash
hostname -I
Use code with caution.
(Exemplo de IP na rede SENAI: 10.107.140.37)
B. Arquivo app/Dockerfile:
dockerfile
FROM python:3.11-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY ./app .

EXPOSE 8501
CMD ["streamlit", "run", "la_pasta_login.py", "--server.port=8501", "--server.address=0.0.0.0", "--server.headless=true"]
Use code with caution.
C. Arquivo docker-compose.yml (na raiz la-pasta-delivery/):
yaml
services:
  app:
    build:
      context: .
      dockerfile: app/Dockerfile
    container_name: la_pasta_app
    command: streamlit run la_pasta_login.py --server.port=8501 --server.address=0.0.0.0 --server.headless=true
    ports:
      - "8501:8501"
      - "8502:8501"
    volumes:
      - ./app:/app
    networks:
      - delivery_net
    restart: always

  web:
    image: nginx:alpine
    container_name: la_pasta_web
    ports:
      - "80:80"
      - "8080:80"
    volumes:
      - ./web:/usr/share/nginx/html:ro
    networks:
      - delivery_net
    restart: always

  dns:
    image: jpillora/dnsmasq
    container_name: la_pasta_dns
    cap_add:
      - NET_ADMIN
    ports:
      - "53:53/udp"
      - "53:53/tcp"
    volumes:
      - ./dns/dnsmasq.conf:/etc/dnsmasq.conf:ro
    networks:
      - delivery_net
    restart: always

networks:
  delivery_net:
    driver: bridge
Use code with caution.
D. Arquivo dns/dnsmasq.conf:
• Trocar qualquer 127.0.0.1 pelo IP real da VM Servidor (ex: address=/lapasta.local/10.107.140.37).
E. Comandos para liberar porta 53, ativar boot automático e subir containers:
bash
sudo systemctl stop systemd-resolved 2>/dev/null || true
sudo systemctl disable systemd-resolved 2>/dev/null || true
sudo systemctl enable docker
docker compose up -d --build
Use code with caution.
(Se alterar o dnsmasq.conf depois, rode: docker restart la_pasta_dns).

3. CONFIGURAÇÃO DOS CLIENTES (VMs WINDOWS 10 E DEBIAN 13)

A. VM Windows 10 (Cliente):
1. Win + R > digite ncpa.cpl > Enter.
2. Botão direito na placa de rede ativa > Propriedades > duplo clique em Protocolo IP Versão 4 (TCP/IPv4).
3. Marcar Usar os seguintes endereços de servidor DNS:
	• Servidor DNS preferencial: IP_DA_VM_SERVIDOR (ex: 10.107.140.37)
	• Servidor DNS alternativo: deixar em branco.
4. Clicar em OK.
B. VM Debian 13 (Cliente):
1. Abrir Configurações de Rede (ícone de rede) > engrenagem da conexão com fio > aba IPv4.
2. Desativar Automático em DNS.
3. No campo DNS, colocar o IP_DA_VM_SERVIDOR (ex: 10.107.140.37) e clicar em Aplicar.
4. Desligar e ligar a conexão de rede na chavinha para atualizar.

4. ENDEREÇOS DE TESTE NO NAVEGADOR DOS CLIENTES

• Landing Page (Web): http://lapasta.local:8080 (ou http://IP_DO_SERVIDOR:8080)
• Sistema / Login (App): http://lapasta.local (ou http://IP_DO_SERVIDOR:8501)
