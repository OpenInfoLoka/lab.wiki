FROM python:3

RUN apt-get update && apt-get install -y ¥
    Build-essential ¥
    Gfortran ¥
    Libblas-dev ¥
    Liblapack-dev ¥
    Libxft-dev ¥
    && rm -rf /var/lib/apt/lists/*

RUN echo ‘export LD_LIBRARY_PATH=“/use/local/lib:$LD_LIBRARY_PATH”’ >> ~/.bash_profile && ¥
    . ~/.bash_profile && ¥
    Cd ~ && ¥
    Git clone https://github.com/taku910/mecab.git && ¥
    Cd mecab/mecab && ¥
    ./configure —enable-UTF8-only
    # Ommitted Please some copy & paste

RUN pip3 Jupiter,jumpy, script,sick it-learn, matplotlib, pandas, Medan-python3, neologism, seaborn
