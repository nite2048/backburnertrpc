<script>
     import { onMount } from 'svelte'
     import page from 'page'
     import Landing from './routes/Landing.svelte'
     import Register from './routes/Register.svelte';
     import Home from './routes/Home.svelte'
     import AmbientGradient from './routes/AmbientGradient.svelte'

     let current

     page('/', () => {
          current = Landing;
     });

     page('/register', () => {
          current = Register;
     });

     page('/home', () => {
          current = Home;
     });
     page('/experiments/ambient-gradient', () => {
          current = AmbientGradient;
     });

     page.start();

     onMount(() => {

          const rippleDurationMs = 500
          const rippleStartScale = 0.1
          const haloFadeInMs = 500
          const borderGlowFadeMs = 200

          const rootStyle = document.documentElement.style;
          rootStyle.setProperty('--app-halo-fade-in', `${haloFadeInMs}ms`);
          rootStyle.setProperty('--app-border-glow-fade', `${borderGlowFadeMs}ms`);

          const reducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)');
          const glowSurface = '.halo, .border-glow';
          const glowTarget = `${glowSurface}, .halo-group, .border-glow-group`;
          const borderRims = new WeakMap();

          function syncBorderRim(surface) {
               if (!(surface instanceof HTMLElement) || !surface.isConnected) return;

               let rim = borderRims.get(surface);
               if (!surface.classList.contains('border-glow')) {
                    rim?.remove();
                    borderRims.delete(surface);
                    return;
               }

               if (!rim) {
                    rim = document.createElement('div');
                    rim.className = 'border-glow-rim';
                    rim.setAttribute('aria-hidden', 'true');
                    borderRims.set(surface, rim);
               }
               if (rim.parentElement !== surface) surface.append(rim);
          }

          function addBorderRims(root) {
               if (!(root instanceof Element)) return;

               if (root.matches('.border-glow')) syncBorderRim(root);
               root.querySelectorAll('.border-glow').forEach(syncBorderRim);
          }

          addBorderRims(document.body);
          const borderObserver = new MutationObserver(records => {
               for (const record of records) {
                    syncBorderRim(record.target);
                    for (const node of record.addedNodes) addBorderRims(node);
               }
          });
          borderObserver.observe(document.body, {
               subtree: true,
               childList: true,
               attributes: true,
               attributeFilter: ['class']
          });

          function moveGlow(event) {
               const target = event.target;
               if (!(target instanceof Element)) return;

               const surfaces = new Set();
               for (let element = target.closest(glowTarget); element;
                    element = element.parentElement?.closest(glowTarget)) {
                    if (element instanceof HTMLElement && element.matches(glowSurface)) surfaces.add(element);
                    const haloGroup = element.classList.contains('halo-group');
                    const borderGroup = element.classList.contains('border-glow-group');
                    if (!haloGroup && !borderGroup) continue;

                    for (const child of element.children) {
                         if (!(child instanceof HTMLElement)) continue;
                         if ((haloGroup && child.classList.contains('halo')) ||
                             (borderGroup && child.classList.contains('border-glow'))) surfaces.add(child);
                    }
               }

               const positions = Array.from(surfaces, surface => {
                    const rect = surface.getBoundingClientRect();
                    return {
                         surface,
                         x: event.clientX - rect.left - surface.clientLeft,
                         y: event.clientY - rect.top - surface.clientTop
                    };
               });
               for (const { surface, x, y } of positions) {
                    surface.style.setProperty('--mouse-x', `${x}px`);
                    surface.style.setProperty('--mouse-y', `${y}px`);
               }
          }

          function ripple(event) {
               const target = event.target;
               const surface = target instanceof Element ? target.closest('.ripple') : null;

               if (!(surface instanceof HTMLElement) || surface.matches(':disabled') || reducedMotion.matches) return;

               const rect = surface.getBoundingClientRect();
               const width = surface.clientWidth;
               const height = surface.clientHeight;
               const x = event.detail === 0 ? width / 2 : event.clientX - rect.left - surface.clientLeft;
               const y = event.detail === 0 ? height / 2 : event.clientY - rect.top - surface.clientTop;
               const radius = Math.hypot(Math.max(x, width - x), Math.max(y, height - y));
               const wave = document.createElement('span');

               wave.className = 'ripple-wave';
               wave.setAttribute('aria-hidden', 'true');
               wave.style.left = `${x}px`;
               wave.style.top = `${y}px`;
               wave.style.setProperty('--ripple-diameter', `${radius * 2}px`);
               surface.append(wave);

               const animation = wave.animate([
                    { transform: `scale(${rippleStartScale})`, opacity: 1 },
                    { transform: 'scale(1)', opacity: 0 }
               ], { duration: rippleDurationMs, easing: 'ease-out' });
               animation.onfinish = animation.oncancel = () => wave.remove();
          }

          document.addEventListener('pointermove', moveGlow, { capture: true, passive: true });
          document.addEventListener('pointerdown', moveGlow, { capture: true, passive: true });
          document.addEventListener('click', ripple, true);
          return () => {
               rootStyle.removeProperty('--app-halo-fade-in');
               rootStyle.removeProperty('--app-border-glow-fade');
               borderObserver.disconnect();
               for (const rim of document.querySelectorAll('.border-glow-rim')) {
                    if (rim === borderRims.get(rim.parentElement)) rim.remove();
               }
               document.removeEventListener('pointermove', moveGlow, true);
               document.removeEventListener('pointerdown', moveGlow, true);
               document.removeEventListener('click', ripple, true);
          };
     });

</script>

<svelte:head>
     <link rel="preconnect" href="https://fonts.googleapis.com">
     <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
     <link href="https://fonts.googleapis.com/css2?family=Grenze:ital,wght@0,100..900;1,100..900&family=Space+Mono:ital,wght@0,400;0,700;1,400;1,700&display=swap" rel="stylesheet">
</svelte:head>

<main>
     <svelte:component this={current}></svelte:component>
</main>

<style>
       main {
          width: 100svw;
          height: 99.7svh;

          background: repeating-linear-gradient(135deg, transparent 0 5px, var(--pattern) 5px 10px);
          background-size: 200% 200%;
          background-position: 0% 0%;

          display: flex;
          align-items: center;
          justify-content: center;
          flex-direction: column;

          user-select: none;
          z-index: -2;
          animation:stripes 120s linear infinite;
       }

     /* Bypass the mask and create a shadow effect on the background */
     main::before {
          content: '';

          position: absolute;
          bottom: 0;
          right: 0;

          width: 100%;
          height: 15%;

          z-index: -1;

          box-shadow: 0px -20px 50px 20px rgba(0, 0, 0, 0.7);
          background: var(--bg);
       }

    	main::after {
          content: '';

          position: absolute;
          bottom: 0;
          right: 0;

          width: 100%;
          bottom: -2px;
          height: 22%;

          z-index: -1;
          background: rgba(241, 231, 53);
          box-shadow: 0px -20px 50px 20px rgba(0, 0, 0, 0.7);
          mask: conic-gradient(from 135deg at top, #0000, #000 1deg 89deg, #0000 90deg) 50% / 50px 100%;
     }

     @keyframes stripes {
          to {
               background-position : 100% 100%;
          }
     }

     @media (max-width: 600px) {

     }
</style>
