<section class="flex w-full h-full justify-center items-center flex-col">
     <div class="flex gap-2 halo-group border-glow-group">
          <button class='halo ripple border-glow random-button'>Xenophobia is cool</button>
          <button class='halo ripple border-glow random-button'>High on pot use</button>
     </div>
     <div class="flex gap-2 mt-2 halo-group border-glow-group">
          <div class="halo ripple border-glow random-card">Somebody cure my balatro addication</div>
          <div class="halo border-glow random-card">what even is a sedative</div>
          <div class="ripple border-glow random-card">furries arent human</div>
     </div>
     <button type="button" class="border-glow random-button border-demo">Border glow</button>
</section>


<style>
     
     .random-button{
          color: white;
          width: 10rem;
          height: 4rem;
          z-index: 1;
          border-radius: 0.75rem;
     }

     .random-card{
          display: flex;
          width: 10rem;
          height: 10rem;
          align-items: center;
          justify-content: center;
          border-radius: 1rem;
          text-align: center;
          color: white;
     }

     .border-glow{
          background-color: #181818;
          box-shadow: inset 0 0 0 var(--border-glow-width, 1px) rgb(255 255 255 / 0.1);
     }

     .border-demo{
          margin-top: 1rem;
     }
</style>
