# <modelo> · hardware

Fatos de plataforma confirmados nesta máquina. O estado vivo fica em `estado.md`.

## Hardware (medido)

- Modelo e identificador (ex.: `Macmini6,2`, `MacBookAir7,2`), ano:
- CPU; AVX2? x86-64-v3? (`/lib64/ld-linux-x86-64.so.2 --help | grep v3`):
- RAM (e máximo da máquina):
- Discos com serial (`lsblk -d -o NAME,MODEL,SERIAL,SIZE,ROTA,TRAN`); SMR ou CMR?:
- Rede com fio (chip, driver, velocidade):
- Wi-Fi (chip, tem driver?):
- Chip T2? Apple Silicon?
- Bateria (se notebook): ciclos, condição, estufamento:
- Consumo medido na tomada (parado / carga):

## Religar após queda de energia

- Método (BIOS, pmset, setpci, nativo):
- Testado tirando da tomada em AAAA-MM-DD:

## Ventoinha e temperatura

- Teste de 3 min com todos os núcleos a 100%: temperatura máxima, rpm:
- Controle de ventoinha (SMC, mbpfan, BIOS):
- Turbo:

## Discos

- Sistema:
- Backup (UUID, ponto de montagem, áreas):
- SMART longo (data, resultado, atributos 5/197/198/199):
