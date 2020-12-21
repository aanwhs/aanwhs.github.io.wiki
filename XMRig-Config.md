1. Download [XMRig](https://xmrig.com/download)
2. Go to [XMRig config generator & editor](https://config.xmrig.com)
3. Select the mining device you are using



***



# Example for CPU (Monero)

## Windows

Version: 2.14.x

Algorithm: CryptoNight

OS: Windows

Pool: stratum+tcp://pool.minexmr.com:4444

Wallet Address: 8AqeWvmv1aZJwpZRGFeMA1Y43bC6dyw33AEoCotaSQzXBMauz8je2jFJWtneooXq5tNdeiy15rV3jFTXnVw87MMwENo9Eov

Password: aanwhs

Limit maximum CPU usage: 50%

> xmrig.exe --donate-level 1 --max-cpu-usage 50 -o pool.minexmr.com:4444 -u 8AqeWvmv1aZJwpZRGFeMA1Y43bC6dyw33AEoCotaSQzXBMauz8je2jFJWtneooXq5tNdeiy15rV3jFTXnVw87MMwENo9Eov -p aanwhs -k

## Linux

Version: 2.14.x

Algorithm: CryptoNight

OS: Linux

Pool: stratum+tcp://pool.minexmr.com:4444

Wallet Address: 8AqeWvmv1aZJwpZRGFeMA1Y43bC6dyw33AEoCotaSQzXBMauz8je2jFJWtneooXq5tNdeiy15rV3jFTXnVw87MMwENo9Eov

Password: aanwhs

Limit maximum CPU usage: 50%

> ./xmrig --donate-level 1 --max-cpu-usage 50 -o pool.minexmr.com:4444 -u 8AqeWvmv1aZJwpZRGFeMA1Y43bC6dyw33AEoCotaSQzXBMauz8je2jFJWtneooXq5tNdeiy15rV3jFTXnVw87MMwENo9Eov -p aanwhs -k