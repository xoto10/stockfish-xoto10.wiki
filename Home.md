Welcome to the stockfish-xoto10 wiki!

    
    # check progress in cute.out / cutemc.log
    
    export work=${2:-cute.out}
    export end=cutemc.log
    
    if [[ -z "$2" ]] ; then
       work="$(\ls -t cute_[0-9]*.out | head -1)"
    fi
    
    
    function process
    {
        export outl=""
        while read line
        do
            case "$line" in
                *1/2*)
                    outl="$outl"$(echo "$line" | sed 's/1\/2 .*//')$'\n'
                    draws="${draws}x"
                    ;;
                *Finished\ game*)
                    #Finished game 3 (sf_master vs malfish): 0-1 {Black mates}
                    outl="$outl"$(echo "$line" | sed 's/(\(.*\) vs \(.*\))\(.*\)Black/(\1 vs \2)\3\2/' \
                                        | sed 's/(\(.*\) vs \(.*\))\(.*\)White/(\1 vs \2)\3\1/')$'\n'
                    #echo $line
                    case "$line" in
                        *\ 1-0\ *)
                            wins=${wins}w
                            ;;
                        *\ 0-1\ *)
                            wins=${wins}b
                            ;;
                    esac
                    ;;
                *Finished\ match*)
                    echo $line
                    ;;
            esac
    
            gn=$(echo "$line" | cut -d" " -f3)
            if [[ "$gn" ]] ; then
                gn2=$(echo "$gn%2" | bc)
                if [[ $gn2 = 0 ]] ; then
                    if [[ "$draws" != xx && "$wins" != ww && "$wins" != bb ]] ; then
                        echo -n "$outl"
                        echo "."
                    fi
                    outl=
                    draws=
                    wins=
                fi
            fi
        done
    }
    
    
    if [[ $work -nt $end ]] ; then
        grep Fini "$work" | sort -t" " -nk3 | process
        grep -F "Score of" $work | tail -1
    else
        if [[ "$1" ]] ; then
            grep Fini "$work" | sort -t" " -nk3 | process
        fi
        tail -1 $end
        grep -F "Score of" $work | tail -1
    fi
    
