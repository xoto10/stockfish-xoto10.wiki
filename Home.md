Welcome to the stockfish-xoto10 wiki!

    #!/bin/bash

    # run cutechess
    CD=/home/mc/Data/sf/cutechess-cli
    export day=$(date +%d)
    export OUT=$(basename $0).out
    export pgn=$(basename $0)_${day}.pgn

    \rm $OUT 2>/dev/null


    $CD/cutechess-cli \
        -repeat -rounds ${1:-1} -games 2 -concurrency 3 \
        -openings file=../../../arenalinux_64bit_1.1/Books/2moves_v1.pgn \
                  format=pgn order=random plies=6 \
        -pgnout $pgn \
        -engine cmd=stockfish_master name=sf_master \
                initstr="setoption name Move Overhead value 50" \
                "option.Move Overhead=50" \
        -engine cmd=stockfish_mc   name=malfish \
                initstr="setoption name Move Overhead value 50" \
                "option.Debug Log File=sfmc.log" \
                "option.Move Overhead=50" \
        -each proto=uci option.Threads=1 \
              tc=300+0 option.Hash=4 \
        >$OUT 2>&1

              #option.SyzygyPath=““ \
        #-debug \

    set -v
    grep -F malfish cute.out >cutemc.log
    set +v
    #grep -F sf_main cute.out >cutemain.log

