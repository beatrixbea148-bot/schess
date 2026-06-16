# schess
#board{
    width:min(90vw,700px);
    aspect-ratio:1/1;
}

.square-55d63{
    transition:background .2s;
}.last-move{
    background:rgba(255,255,0,.4)!important;
}let lastMove = null;

function onDrop(source,target){

    const move = game.move({
        from:source,
        to:target,
        promotion:'q'
    });

    if(move===null)
        return 'snapback';

    lastMove = move;

    updateStatus();
    updateMoves();
    highlightLastMove();
}function greySquare(square){

    const el =
    document.querySelector(
      '.square-' + square
    );

    if(el){
        el.style.background =
        '#a9a9a9';
    }
}function onMouseoverSquare(square){

    const moves =
    game.moves({
      square:square,
      verbose:true
    });

    if(moves.length===0)
        return;

    greySquare(square);

    moves.forEach(move=>{
        greySquare(move.to);
    });
}const cg = Chessground(
document.getElementById("board"),
{
    movable:{
        free:false,
        color:"white"
    },

    premovable:{
        enabled:true
    },

    highlight:{
        lastMove:true,
        check:true
    }
});<div id="lastMove">
Last move: —
</div>document
.getElementById(
"lastMove"
).innerHTML =
"Last move: " +
move.from +
" → " +
move.to;.white-1e1d7{
    background:#f0d9b5!important;
}

.black-3c85d{
    background:#b58863!important;
}
