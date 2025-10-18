// ==UserScript==
// @name         YouTube Ad Easer (Skip & Hide)
// @namespace    https://example.local/yt-ad-easer
// @version      1.3.0
// @description  Hide banner/overlay ads, auto-click Skip, and speed through video ads on YouTube
// @match        https://www.youtube.com/*
// @match        https://m.youtube.com/*
// @run-at       document-start
// @grant        none
// ==/UserScript==

(function () {
  "use strict";

  // --- CSS to hide common ad UI containers ---
  const adHidingCSS = `
    #player-ads,
    .ytp-ad-module,
    .ytp-paid-content-overlay,
    ytd-display-ad-renderer,
    ytd-player-legacy-desktop-watch-ads-renderer,
    ytd-promoted-video-renderer,
    ytd-promoted-sparkles-web-renderer,
    ytd-promoted-sparkles-text-search-renderer,
    ytd-merch-shelf-renderer,
    tp-yt-paper-dialog.ytd-popup-container:has(ytd-mealbar-promo-renderer),
    .ytd-ad-slot-renderer,
    .ytd-in-feed-ad-layout-renderer,
    ytd-ad-slot-renderer,
    .ytp-ad-image-overlay,
    .ytp-ad-overlay-slot,
    .ytp-ad-text {
      display: none !important;
      opacity: 0 !important;
      visibility: hidden !important;
      height: 0 !important;
      width: 0 !important;
      pointer-events: none !important;
    }
  `;

  // Inject CSS as early as possible
  function injectAdCSS() {
    if (document.getElementById("yt-ad-easer-style")) return;
    const style = document.createElement("style");
    style.id = "yt-ad-easer-style";
    style.textContent = adHidingCSS;
    (document.head || document.documentElement).appendChild(style);
  }
  injectAdCSS();

  // --- Helpers ---
  const $ = (sel, root = document) => root.querySelector(sel);

  function onReady(fn) {
    if (document.readyState === "complete" || document.readyState === "interactive") {
      fn();
    } else {
      document.addEventListener("DOMContentLoaded", fn, { once: true });
    }
  }

  // Wait for an element to appear
  function waitFor(selector, { root = document, timeout = 10000 } = {}) {
    return new Promise((resolve, reject) => {
      const el = root.querySelector(selector);
      if (el) return resolve(el);
      const obs = new MutationObserver(() => {
        const el2 = root.querySelector(selector);
        if (el2) {
          obs.disconnect();
          resolve(el2);
        }
      });
      obs.observe(root, { childList: true, subtree: true });
      setTimeout(() => {
        obs.disconnect();
        reject(new Error("Timeout waiting for " + selector));
      }, timeout);
    });
  }

  // Click a button if it exists
  function clickIfExists(selector) {
    const btn = $(selector);
    if (btn) {
      btn.click();
      return true;
    }
    return false;
  }

  // Handle the "ad showing" phase (YouTube adds class 'ad-showing' to the player)
  function handleAdPhase(video, playerRoot) {
    if (!video) return;

    const prevMuted = video.muted;
    const prevRate = video.playbackRate;

    try {
      // Mute and fast-forward through the ad until Skip is available or ad ends
      video.muted = true;
      video.playbackRate = 16;

      const tick = setInterval(() => {
        // Aggressively try to close/skip any ad UI
        clickIfExists('.ytp-ad-skip-button');
        clickIfExists('.ytp-ad-overlay-close-button');
        clickIfExists('.ytp-ad-skip-button-modern');
        clickIfExists('.ytp-ad-skip-button-slot');

        const isAd = playerRoot.classList.contains('ad-showing');
        if (!isAd) {
          clearInterval(tick);
          video.playbackRate = prevRate || 1;
          video.muted = prevMuted;
        }
      }, 150);
    } catch {
      // Fallback restore
      video.playbackRate = 1;
      video.muted = false;
    }
  }

  // Observe the player and react to ad state changes
  function attachPlayerObserver(player) {
    if (!player || player.__ytAdEaserObs) return;

    const video =
      player.querySelector('video.html5-main-video') ||
      player.querySelector('video') ||
      document.querySelector('video');

    const obs = new MutationObserver(() => {
      // Close overlays as soon as they appear
      clickIfExists('.ytp-ad-overlay-close-button');
      clickIfExists('.ytp-ad-skip-button');
      clickIfExists('.ytp-ad-skip-button-modern');

      const isAd = player.classList.contains('ad-showing');
      if (isAd) handleAdPhase(video, player);
    });

    obs.observe(player, { attributes: true, attributeFilter: ['class'] });
    player.__ytAdEaserObs = obs;
  }

  // Initialize on watch pages
  async function initOnWatchPage() {
    try {
      const player = await waitFor('#movie_player', { timeout: 15000 });
      attachPlayerObserver(player);

      // Observe the whole page to auto-close new overlays
      const pageObs = new MutationObserver(() => {
        clickIfExists('.ytp-ad-overlay-close-button');
        clickIfExists('.ytp-ad-skip-button');
        clickIfExists('.ytp-ad-skip-button-modern');
      });
      pageObs.observe(document.body, { childList: true, subtree: true });

    } catch {
      // Couldn’t find the player in time — safe to ignore
    }
  }

  // Hook YouTube’s SPA navigation
  function hookYTRouter() {
    window.addEventListener('yt-navigate-finish', () => {
      injectAdCSS();
      if (location.pathname === '/watch') initOnWatchPage();
    });

    // First load
    onReady(() => {
      if (location.pathname === '/watch') initOnWatchPage();
    });
  }

  hookYTRouter();

  // Safety net: keep CSS active and close overlays if YouTube updates its DOM
  setInterval(() => {
    injectAdCSS();
    clickIfExists('.ytp-ad-overlay-close-button');
  }, 2000);
})();
