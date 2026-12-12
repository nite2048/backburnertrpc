<section class=" w-full h-full flex items-center justify-center">
	<div class="liquidGlass halo-group border-glow-group container shadow p-8!">
	     <div class="highlight"></div>
          <span>login.</span>
		<button class="halo ripple border-glow" style="color: rgb(0, 150, 0); text-shadow: rgb(0, 150, 0) 0px 0px 35px;">with github</button>
		<button class="halo ripple border-glow" style="color: rgb(53, 63, 241); text-shadow: rgb(53, 63, 241) 0px 0px 35px;">with google</button>
		<p class="hidden">cant login?</p>
	</div>
</section>


<svg style="display: none">
    <filter
        id="glass-distortion"
        x="0%"
        y="0%"
        width="100%"
        height="100%"
        filterUnits="objectBoundingBox"
    >
        <feTurbulence
            type="fractalNoise"
            baseFrequency="0.01 0.01"
            numOctaves="1"
            seed="5"
            result="turbulence"
        />

        <feComponentTransfer in="turbulence" result="mapped">
            <feFuncR
                type="gamma"
                amplitude="1"
                exponent="10"
                offset="0.5"
            />
            <feFuncG
                type="gamma"
                amplitude="0"
                exponent="1"
                offset="0"
            />
            <feFuncB
                type="gamma"
                amplitude="0"
                exponent="1"
                offset="0.5"
            />
        </feComponentTransfer>

        <feGaussianBlur
            in="turbulence"
            stdDeviation="3"
            result="softMap"
        />

        <feSpecularLighting
            in="softMap"
            surfaceScale="5"
            specularConstant="1"
            specularExponent="100"
            lighting-color="white"
            result="specLight"
        >
            <fePointLight x="-200" y="-200" z="300" />
        </feSpecularLighting>

        <feComposite
            in="specLight"
            operator="arithmetic"
            k1="0"
            k2="1"
            k3="1"
            k4="0"
            result="litImage"
        />

        <feDisplacementMap
            in="SourceGraphic"
            in2="softMap"
            scale="150"
            xChannelSelector="R"
            yChannelSelector="G"
        />
    </filter>
</svg>

<style>
     .container{

          align-items: start;
          gap: 0
     }

     .liquidGlass::before{
          content: '';
          height: 100%;
          width: 100%;

          position: absolute;
          z-index: 1;
          inset: 0;

          border-radius: inherit;

          backdrop-filter: blur(1.5px);
          filter: url(#glass-distortion);

          overflow: hidden;
          isolation: isolate;
     }

     .shadow {
         box-shadow:
             0 6px 6px rgba(0, 0, 0, 0.2),
             0 0 20px rgba(0, 0, 0, 0.1)
     }

     .highlight {
          position: absolute;
          inset: 0;
          z-index: 2;
          border-radius: inherit;
          pointer-events: none;
          backdrop-filter: blur(2px) saturate(1.1);
          background: linear-gradient(145deg,
               rgb(255 255 255 / 14%),
               rgb(255 255 255 / 4%) 35%,
               rgb(255 255 255 / 2%) 70%,
               rgb(255 255 255 / 10%)
          );
          box-shadow:
               inset 0 0 0 1px rgb(255 255 255 / 20%),
               inset 1px 1px 1px rgb(255 255 255 / 40%),
               inset 0 0 18px rgb(255 255 255 / 7%);
     }

     span {
     	color: var(--primary);
     	text-shadow: rgba(241, 231, 53, 0.6) 0px 0px 35px;
     	font-size: 2rem;
     	text-decoration: underline;
     }


     button{
          --effect-size: 0.6;
          --ripple-diameter: 30rem;
          --ripple-speed: 350;
          --ripple-color: rgba(241, 231, 53, 1);
          --border-glow-color: 241 231 53;
          --border-glow-intensity: 0.4;
          --ripple-opacity: 1;


          
          width: 100%;
		height: 3.25rem;
		font-size: 1.25rem;
		border-radius: 0.5rem;
		margin-bottom: min(1rem, 4%);
		background-color: rgba(255, 255, 255, 0.06);
     }

	@media (max-width: 600px) {
		.shadow {
			box-shadow: 0px 0px 40px 0px rgba(0, 0, 0, 0.35);
		}
	}
</style>
