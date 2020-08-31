<themes>
<theme name="Angle">
<style>
input.droptarget {
align-content: center;
background:pink;
}
input.droptarget.dropped {
transform: rotate(20deg);
background:red;
}
input.droptarget.active {
  border-radius: 50%;
  padding:4px;
  color: blue;
}
</style>
</theme>
<theme name="Wobble">
<style>
.que.gapfill .droptarget.dropped {
        animation: shake 0.5s;
        animation-iteration-count: 1;
      }

      @keyframes shake {
        0% { transform: translate(1px, 1px) rotate(0deg); }
        10% { transform: translate(-1px, -2px) rotate(-1deg); }
        20% { transform: translate(-3px, 0px) rotate(1deg); }
        30% { transform: translate(3px, 2px) rotate(0deg); }
        40% { transform: translate(1px, -1px) rotate(1deg); }
        50% { transform: translate(-1px, 2px) rotate(-1deg); }
        60% { transform: translate(-3px, 1px) rotate(0deg); }
        70% { transform: translate(3px, 1px) rotate(-1deg); }
        80% { transform: translate(-1px, -1px) rotate(1deg); }
        90% { transform: translate(1px, 2px) rotate(0deg); }
        100% { transform: translate(1px, -2px) rotate(-1deg); }
      }
</style>
</theme>
<theme name="Bulge">
<style>
.draggable:hover{
        -webkit-transform: scale(1.1);
        -ms-transform: scale(1.1);
        transform: scale(1.1);
}
.que.gapfill input.droptarget.dropped {
       -webkit-transform: scale(1.1);
        -ms-transform: scale(1.1);
        transform: scale(1.1);
}
</style>
</theme>
<theme name="Underscore">
<style>

.que.gapfill input.droptarget{
background:none;
 border:none;
  border-bottom: 1px dashed black;
}
.que.gapfill p{
font-size:2em;
}
.que.gapfill input.typetext{
background:none;
 border:none;
  border-bottom: 1px dashed black;
}
.que.gapfill input.typetext:focus{
outline:none;
background:none;
 border:none;
  border-bottom: 1px dashed black;
}
</style>
</theme>
</themes>