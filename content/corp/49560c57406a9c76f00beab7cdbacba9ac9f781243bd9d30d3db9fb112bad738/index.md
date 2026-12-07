---
title: ​Village of Evil
description: W:82 L:1 D:1 Bonus ✅ 46%
image: ./favicon.png
Summary: ✅ 1 - 0 **testims**
date: 2026-12-07T16:41:39.000Z
---
<head>
<link rel="icon" type="image/x-icon" href="./favicon.ico">
</head>
<img align="left" width="50" height="50" src="./favicon.ico" alt="Corp Logo"><img align="right" width="100" height="100" src="./qr.png" alt="QR Code">

```

```
<br>

### Whitestar Bonus ✅ 46%

| Statistic | Value |
| --- | --- |
| ELO Regular | 1638 🔺  (2)|
| ELO Competitive | 1522 🔺  (4)|
| Total Matches | 84 |
| Wins | 82 |
| Losses | 1 |
| Draws | 1 |
| Streak | 82 |
| Streak Record | 82 |
| Flagship | 0 |

---

### Whitestar Match Day

This chart shows the frequency of days of the week when whitestars were matched in your local timezone

<!-- Load Chart.js from jsDelivr CDN -->
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.0.1"></script>

<!-- Create a canvas element where the chart will be rendered -->
<canvas id="myChart" width="400" height="200"></canvas>

<!-- JavaScript code to render the bar chart -->
<script>
    document.addEventListener("DOMContentLoaded", function() {
        // Ensure scanTime is an array; if empty, handle accordingly
        let timestamps = [1796229699,1790876216,1790417453,1790415111,1789982596,1789982590,1789546995,1789546951,1789114340,1789114333,1788681521,1788681511,1788248119,1788248112,1787811498,1787811393,1787296233,1787283204,1786850283,1786850277,1786412712,1786409809,1785977766,1785977700,1785544918,1785544833,1785112782,1785112651,1784680267,1784680211,1784247880,1784247873,1783815840,1783815718,1783382944,1783382944,1782947145,1782947130,1782511879,1782511872,1782078767,1782078739,1781645954,1781645948,1781203976,1781203769,1780770721,1780770581,1780333588,1780333520,1779878651,1779878650,1779445993,1779445987,1779006690,1779006684,1778573022,1778572873,1778045530,1778045522,1777611351,1777611346,1777170773,1777170765,1776736003,1776735997,1776303805,1776303789,1775870850,1775870144,1775437628,1775437622,1775004875,1775004871,1774572225,1774572225,1774139592,1774139592,1773706655,1773706354,1773228592,1773224905,1765326047,1764611473];

        const fontColor = 'rgba(64, 128, 160, 1)';

        // Function to convert Unix timestamps to day of the week (0=Sunday, 6=Saturday)
        function getDayOfWeek(timestamp) {
            return new Date(timestamp * 1000).getDay();
        }

        // Initialize an array to count occurrences for each day of the week
        let dayCounts = [0, 0, 0, 0, 0, 0, 0];

        // Populate the dayCounts array based on the scanTime data
        timestamps.forEach(ts => {
            let dayOfWeek = getDayOfWeek(ts);
            dayCounts[dayOfWeek]++;
        });

        // Chart.js configuration for the bar chart
        const data = {
            labels: ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday'],
            datasets: [{
                data: dayCounts,
                backgroundColor: [
                    'rgba(0, 191, 255, 0.2)',   // Deep Sky Blue (Sunday)
                    'rgba(135, 206, 250, 0.2)', // Light Sky Blue (Monday)
                    'rgba(173, 216, 230, 0.2)', // Light Blue (Tuesday)
                    'rgba(214, 236, 243, 0.2)', // Custom light blue (Wednesday)
                    'rgba(173, 216, 230, 0.2)', // Light Blue (Thursday)
                    'rgba(135, 206, 250, 0.2)', // Light Sky Blue (Friday)
                    'rgba(0, 191, 255, 0.2)'    // Deep Sky Blue (Saturday)
                ],
                borderColor: [
                    'rgba(0, 191, 255, 1)',
                    'rgba(135, 206, 250, 1)',
                    'rgba(173, 216, 230, 1)',
                    'rgba(214, 236, 243, 1)',
                    'rgba(173, 216, 230, 1)',
                    'rgba(135, 206, 250, 1)',
                    'rgba(0, 191, 255, 1)'
                ],
                borderWidth: 1,
                minBarLength: 5
            }]
        };

        const config = {
            type: 'bar',
            data: data,
            options: {
                scales: {
                    y: {
                        beginAtZero: true,
                        ticks: {
                            stepSize: 1,
                            color: fontColor
                        },
                        grid: {
                            color: 'rgba(255, 255, 255, 0.2)'
                        }
                    },
                    x: {
                        ticks: {
                            color: fontColor
                        },
                        grid: {
                            display: false 
                        }
                    }
                },
                plugins: {
                    legend: {
                        display: false
                    }
                }
            }
        };

        // Render the chart
        const ctx = document.getElementById('myChart').getContext('2d');
        const myChart = new Chart(ctx, config);
    });
</script>
    
---
### Recurring Opponents

| Opponent | Wins | Losses | Draws | Total Matches |
| --- | --- | --- | --- | --- |
| [testims](https://ws.tsl.rocks/corp/465d2b104381a677e31f3d998c9c30f74d00418c8f23ef966df077575af456e2/) | 2 | 0 | 0 | 2 |
| [testims](https://ws.tsl.rocks/corp/5a5721b780e7d7d7d4a458424d0e230aa99ec870cb5910a5670bf015a8d36773/) | 2 | 0 | 0 | 2 |
| [testims](https://ws.tsl.rocks/corp/f958a85d95e9006f2c13b4453fdf0f381ac6ec8610b8bbf964eccce0cf0819ef/) | 2 | 0 | 0 | 2 |
| [testims](https://ws.tsl.rocks/corp/c9639c72f7bf8e2243d4179f35e9d1b8ff80cd1572b472490ea20f8106b953fb/) | 2 | 0 | 0 | 2 |
| [testims](https://ws.tsl.rocks/corp/f80dbcaaad10572cdd054e4637d9bd88bfde00320d457156102d171c70fa94de/) | 2 | 0 | 0 | 2 |
| [testims](https://ws.tsl.rocks/corp/5ce9ae99780352f9b7fe1dacca9ef2000b457dafb4506ec59457e635a13b08b2/) | 2 | 0 | 0 | 2 |
| [testims](https://ws.tsl.rocks/corp/bcc9026886c36780af029d29f034d1dd3f7d42ecd22cdcc30d402c13e96b9a93/) | 2 | 0 | 0 | 2 |
| [testims](https://ws.tsl.rocks/corp/7a5e36248c058b4fbd511b6d2b5bf9f64c2d9b8f24620710881e73c1edd51791/) | 2 | 0 | 0 | 2 |
| [testims](https://ws.tsl.rocks/corp/eee70f3701cd981aac585d6190ea13aaa762a13925f93068cff629b562da9a39/) | 2 | 0 | 0 | 2 |
| [testims](https://ws.tsl.rocks/corp/5b916d7f0fec5c3005894a9d38ff89de1a413f31d47d7d8801f88bb8ab4f7f85/) | 2 | 0 | 0 | 2 |
| [testims](https://ws.tsl.rocks/corp/b7393e74e38f87d770de0d5658916315592c258ce4c214811f1d65bd47300c88/) | 2 | 0 | 0 | 2 |
| [testims](https://ws.tsl.rocks/corp/aab07177366f7b71bbc93de2b780892728c580f51cb0c6e5c32c8ce3b0122d93/) | 2 | 0 | 0 | 2 |
| [testims](https://ws.tsl.rocks/corp/aa328c2e0accb28ccf9a8a852cdc92c63ed8aee8d7a098e7458a3be9fc0fee27/) | 2 | 0 | 0 | 2 |
| [testims](https://ws.tsl.rocks/corp/2da2e9f5866ab2ebc07f7f9c5ed44e269b4084b64ce6d2d1a291198ee1961b6f/) | 2 | 0 | 0 | 2 |
| [testims](https://ws.tsl.rocks/corp/7c868ca4f94359af233da3627d7e47d79dc67e823f4541ad27e7aa4c0391ccb5/) | 2 | 0 | 0 | 2 |
| [testims](https://ws.tsl.rocks/corp/a13727c0790f0c8bc325172ec1aa0e2297126031aa41a6282505304404650476/) | 2 | 0 | 0 | 2 |
| [testims](https://ws.tsl.rocks/corp/7b715ae7f4e3fc467902b77eaa24a915a0c439c03d8ff3be03c63dc3f21bcbf4/) | 2 | 0 | 0 | 2 |
| [testims](https://ws.tsl.rocks/corp/f8a882798747f0854b370ea3409480dec566c97a54e2eff0dfa111d2ec8d6a1e/) | 2 | 0 | 0 | 2 |
| [testims](https://ws.tsl.rocks/corp/e63e3608e0709e22c835cf2f1462a031e527c267fe1e8dce428725cc1df7d429/) | 2 | 0 | 0 | 2 |
| [testims](https://ws.tsl.rocks/corp/285fae5647ba548e155aad7e07727c222a21afd073a8b1fa44c9d1b36f50f2dc/) | 2 | 0 | 0 | 2 |
| [testims](https://ws.tsl.rocks/corp/3095ce2b0d719ee72a00d24b648ef5d9cdceaf244896a4cbd6a197f68182abf7/) | 2 | 0 | 0 | 2 |
| [testims](https://ws.tsl.rocks/corp/e1052af2654b9f72524cd4ca81ab6cb9b0d3e13aea342adcafb1bf67ae7b5c82/) | 2 | 0 | 0 | 2 |
| [testims](https://ws.tsl.rocks/corp/be1b1feebabadd79c2ff80e92a10622905584df700a4b0370c274df39adf6df1/) | 2 | 0 | 0 | 2 |
| [testims](https://ws.tsl.rocks/corp/0b464b5cbcd4ad7e582f8da7769a74bc4bed8e072f9f63c121224d7bcb4a104a/) | 2 | 0 | 0 | 2 |
| [testims](https://ws.tsl.rocks/corp/665ee1f235d70d64f89548c2a3d5fa0ba5f63ef14ff506cb88e51b21431ad5cc/) | 2 | 0 | 0 | 2 |
| [testims](https://ws.tsl.rocks/corp/a46ccc5ddf1ec32b5b216fd67e56ab142ed460b1eff91f38415a3bd14c0492cf/) | 2 | 0 | 0 | 2 |
| [testims](https://ws.tsl.rocks/corp/a0b72743251928750111e2ca863ecdefa12e3cef87d010438a0f36f7186dc54a/) | 2 | 0 | 0 | 2 |
| [testims](https://ws.tsl.rocks/corp/2514c72973f02a85524c6d1714c123a1c26602e324e452b0010b13fbe854a458/) | 2 | 0 | 0 | 2 |
| [testims](https://ws.tsl.rocks/corp/c0796cc17a9d12fa896e87090cfce730e3b9b88b7e731e6aa31cca6c51b9e733/) | 2 | 0 | 0 | 2 |
| [testims](https://ws.tsl.rocks/corp/0be554950748ff69dda2f0846b842c3f9d7d236fa3175187c9571010ce9fbcb3/) | 2 | 0 | 0 | 2 |
| [testims](https://ws.tsl.rocks/corp/217f313de756edf263f374099c9bab37b99c9bf8320ba9a11348ff28fc4d5fc0/) | 2 | 0 | 0 | 2 |
| [testims](https://ws.tsl.rocks/corp/734e8a0ee63416fb1683ffb0cf186696a3c9ef6258dc7a2f0db43236497cf28a/) | 2 | 0 | 0 | 2 |
| [testims](https://ws.tsl.rocks/corp/150fc3901e5682ea4853e174000989bd932e0246f14a44f04df40cb0e0136f1f/) | 2 | 0 | 0 | 2 |
| [testims](https://ws.tsl.rocks/corp/28b92bd744378e6c6b9a6fe912ed8bf05c8e6e6e4e1c61c086cca1e264ab55cc/) | 2 | 0 | 0 | 2 |
| [testims](https://ws.tsl.rocks/corp/799654851eaef8e8d356ebe029c289611c4eff5a808f28a38a4dcad00cf5928f/) | 2 | 0 | 0 | 2 |
| [testims](https://ws.tsl.rocks/corp/ed5d3a72160068f6f1843eb6e1d206be25e8e4a0d3ff4ad13851aaf8116ae1b9/) | 2 | 0 | 0 | 2 |
| [testims](https://ws.tsl.rocks/corp/5c2909105a7ffd73239dca5ad842e06e4b0fbc18de7e022531dc1b633368ef40/) | 2 | 0 | 0 | 2 |

---
### Match History

|  | Date | Score | Opponent |
| --- | --- | --- | --- |
| ✅ | 2026/12/07 | 1-0 | [testims](https://ws.tsl.rocks/corp/465d2b104381a677e31f3d998c9c30f74d00418c8f23ef966df077575af456e2/) |
| ✅ | 2026/10/06 | 1-0 | [testims](https://ws.tsl.rocks/corp/465d2b104381a677e31f3d998c9c30f74d00418c8f23ef966df077575af456e2/) |
| ✅ | 2026/10/01 | 1-0 | [testims](https://ws.tsl.rocks/corp/5a5721b780e7d7d7d4a458424d0e230aa99ec870cb5910a5670bf015a8d36773/) |
| ✅ | 2026/10/01 | 1-0 | [testims](https://ws.tsl.rocks/corp/5a5721b780e7d7d7d4a458424d0e230aa99ec870cb5910a5670bf015a8d36773/) |
| ✅ | 2026/09/26 | 1-0 | [testims](https://ws.tsl.rocks/corp/f958a85d95e9006f2c13b4453fdf0f381ac6ec8610b8bbf964eccce0cf0819ef/) |
| ✅ | 2026/09/26 | 1-0 | [testims](https://ws.tsl.rocks/corp/f958a85d95e9006f2c13b4453fdf0f381ac6ec8610b8bbf964eccce0cf0819ef/) |
| ✅ | 2026/09/21 | 1-0 | [testims](https://ws.tsl.rocks/corp/c9639c72f7bf8e2243d4179f35e9d1b8ff80cd1572b472490ea20f8106b953fb/) |
| ✅ | 2026/09/21 | 1-0 | [testims](https://ws.tsl.rocks/corp/c9639c72f7bf8e2243d4179f35e9d1b8ff80cd1572b472490ea20f8106b953fb/) |
| ✅ | 2026/09/16 | 1-0 | [testims](https://ws.tsl.rocks/corp/f80dbcaaad10572cdd054e4637d9bd88bfde00320d457156102d171c70fa94de/) |
| ✅ | 2026/09/16 | 1-0 | [testims](https://ws.tsl.rocks/corp/f80dbcaaad10572cdd054e4637d9bd88bfde00320d457156102d171c70fa94de/) |
| ✅ | 2026/09/11 | 1-0 | [testims](https://ws.tsl.rocks/corp/40b82f05093950b98c1ec4012313425aa42c2946e8cea8aa762a8a157b9812a6/) |
| ✅ | 2026/09/11 | 1-0 | [testims](https://ws.tsl.rocks/corp/010ba3891a3d46391cdaececaef974d362bd10f7337faa1968110539dac59d75/) |
| ✅ | 2026/09/06 | 1-0 | [testims](https://ws.tsl.rocks/corp/5ce9ae99780352f9b7fe1dacca9ef2000b457dafb4506ec59457e635a13b08b2/) |
| ✅ | 2026/09/06 | 1-0 | [testims](https://ws.tsl.rocks/corp/5ce9ae99780352f9b7fe1dacca9ef2000b457dafb4506ec59457e635a13b08b2/) |
| ✅ | 2026/09/01 | 1-0 | [testims](https://ws.tsl.rocks/corp/bcc9026886c36780af029d29f034d1dd3f7d42ecd22cdcc30d402c13e96b9a93/) |
| ✅ | 2026/09/01 | 1-0 | [testims](https://ws.tsl.rocks/corp/bcc9026886c36780af029d29f034d1dd3f7d42ecd22cdcc30d402c13e96b9a93/) |
| ✅ | 2026/08/26 | 1-0 | [testims](https://ws.tsl.rocks/corp/7a5e36248c058b4fbd511b6d2b5bf9f64c2d9b8f24620710881e73c1edd51791/) |
| ✅ | 2026/08/26 | 1-0 | [testims](https://ws.tsl.rocks/corp/7a5e36248c058b4fbd511b6d2b5bf9f64c2d9b8f24620710881e73c1edd51791/) |
| ✅ | 2026/08/21 | 1-0 | [testims](https://ws.tsl.rocks/corp/eee70f3701cd981aac585d6190ea13aaa762a13925f93068cff629b562da9a39/) |
| ✅ | 2026/08/21 | 1-0 | [testims](https://ws.tsl.rocks/corp/eee70f3701cd981aac585d6190ea13aaa762a13925f93068cff629b562da9a39/) |
| ✅ | 2026/08/16 | 1-0 | [testims](https://ws.tsl.rocks/corp/5b916d7f0fec5c3005894a9d38ff89de1a413f31d47d7d8801f88bb8ab4f7f85/) |
| ✅ | 2026/08/16 | 1-0 | [testims](https://ws.tsl.rocks/corp/5b916d7f0fec5c3005894a9d38ff89de1a413f31d47d7d8801f88bb8ab4f7f85/) |
| ✅ | 2026/08/11 | 1-0 | [testims](https://ws.tsl.rocks/corp/b7393e74e38f87d770de0d5658916315592c258ce4c214811f1d65bd47300c88/) |
| ✅ | 2026/08/11 | 1-0 | [testims](https://ws.tsl.rocks/corp/b7393e74e38f87d770de0d5658916315592c258ce4c214811f1d65bd47300c88/) |
| ✅ | 2026/08/06 | 1-0 | [testims](https://ws.tsl.rocks/corp/aab07177366f7b71bbc93de2b780892728c580f51cb0c6e5c32c8ce3b0122d93/) |
| ✅ | 2026/08/06 | 1-0 | [testims](https://ws.tsl.rocks/corp/aab07177366f7b71bbc93de2b780892728c580f51cb0c6e5c32c8ce3b0122d93/) |
| ✅ | 2026/08/01 | 1-0 | [testims](https://ws.tsl.rocks/corp/aa328c2e0accb28ccf9a8a852cdc92c63ed8aee8d7a098e7458a3be9fc0fee27/) |
| ✅ | 2026/08/01 | 1-0 | [testims](https://ws.tsl.rocks/corp/aa328c2e0accb28ccf9a8a852cdc92c63ed8aee8d7a098e7458a3be9fc0fee27/) |
| ✅ | 2026/07/27 | 1-0 | [testims](https://ws.tsl.rocks/corp/2da2e9f5866ab2ebc07f7f9c5ed44e269b4084b64ce6d2d1a291198ee1961b6f/) |
| ✅ | 2026/07/27 | 1-0 | [testims](https://ws.tsl.rocks/corp/2da2e9f5866ab2ebc07f7f9c5ed44e269b4084b64ce6d2d1a291198ee1961b6f/) |
| ✅ | 2026/07/22 | 1-0 | [testims](https://ws.tsl.rocks/corp/7c868ca4f94359af233da3627d7e47d79dc67e823f4541ad27e7aa4c0391ccb5/) |
| ✅ | 2026/07/22 | 1-0 | [testims](https://ws.tsl.rocks/corp/7c868ca4f94359af233da3627d7e47d79dc67e823f4541ad27e7aa4c0391ccb5/) |
| ✅ | 2026/07/17 | 1-0 | [testims](https://ws.tsl.rocks/corp/a13727c0790f0c8bc325172ec1aa0e2297126031aa41a6282505304404650476/) |
| ✅ | 2026/07/17 | 1-0 | [testims](https://ws.tsl.rocks/corp/a13727c0790f0c8bc325172ec1aa0e2297126031aa41a6282505304404650476/) |
| ✅ | 2026/07/12 | 1-0 | [testims](https://ws.tsl.rocks/corp/7b715ae7f4e3fc467902b77eaa24a915a0c439c03d8ff3be03c63dc3f21bcbf4/) |
| ✅ | 2026/07/12 | 1-0 | [testims](https://ws.tsl.rocks/corp/7b715ae7f4e3fc467902b77eaa24a915a0c439c03d8ff3be03c63dc3f21bcbf4/) |
| ✅ | 2026/07/06 | 1-0 | [testims](https://ws.tsl.rocks/corp/f8a882798747f0854b370ea3409480dec566c97a54e2eff0dfa111d2ec8d6a1e/) |
| ✅ | 2026/07/06 | 1-0 | [testims](https://ws.tsl.rocks/corp/f8a882798747f0854b370ea3409480dec566c97a54e2eff0dfa111d2ec8d6a1e/) |
| ✅ | 2026/07/01 | 1-0 | [testims](https://ws.tsl.rocks/corp/e63e3608e0709e22c835cf2f1462a031e527c267fe1e8dce428725cc1df7d429/) |
| ✅ | 2026/07/01 | 1-0 | [testims](https://ws.tsl.rocks/corp/e63e3608e0709e22c835cf2f1462a031e527c267fe1e8dce428725cc1df7d429/) |
| ✅ | 2026/06/26 | 1-0 | [testims](https://ws.tsl.rocks/corp/285fae5647ba548e155aad7e07727c222a21afd073a8b1fa44c9d1b36f50f2dc/) |
| ✅ | 2026/06/26 | 1-0 | [testims](https://ws.tsl.rocks/corp/285fae5647ba548e155aad7e07727c222a21afd073a8b1fa44c9d1b36f50f2dc/) |
| ✅ | 2026/06/21 | 1-0 | [testims](https://ws.tsl.rocks/corp/3095ce2b0d719ee72a00d24b648ef5d9cdceaf244896a4cbd6a197f68182abf7/) |
| ✅ | 2026/06/21 | 1-0 | [testims](https://ws.tsl.rocks/corp/3095ce2b0d719ee72a00d24b648ef5d9cdceaf244896a4cbd6a197f68182abf7/) |
| ✅ | 2026/06/16 | 1-0 | [testims](https://ws.tsl.rocks/corp/e1052af2654b9f72524cd4ca81ab6cb9b0d3e13aea342adcafb1bf67ae7b5c82/) |
| ✅ | 2026/06/16 | 1-0 | [testims](https://ws.tsl.rocks/corp/e1052af2654b9f72524cd4ca81ab6cb9b0d3e13aea342adcafb1bf67ae7b5c82/) |
| ✅ | 2026/06/11 | 1-0 | [testims](https://ws.tsl.rocks/corp/be1b1feebabadd79c2ff80e92a10622905584df700a4b0370c274df39adf6df1/) |
| ✅ | 2026/06/11 | 1-0 | [testims](https://ws.tsl.rocks/corp/be1b1feebabadd79c2ff80e92a10622905584df700a4b0370c274df39adf6df1/) |
| ✅ | 2026/06/06 | 1-0 | [testims](https://ws.tsl.rocks/corp/0b464b5cbcd4ad7e582f8da7769a74bc4bed8e072f9f63c121224d7bcb4a104a/) |
| ✅ | 2026/06/06 | 1-0 | [testims](https://ws.tsl.rocks/corp/0b464b5cbcd4ad7e582f8da7769a74bc4bed8e072f9f63c121224d7bcb4a104a/) |
| ✅ | 2026/06/01 | 1-0 | [testims](https://ws.tsl.rocks/corp/665ee1f235d70d64f89548c2a3d5fa0ba5f63ef14ff506cb88e51b21431ad5cc/) |
| ✅ | 2026/06/01 | 1-0 | [testims](https://ws.tsl.rocks/corp/665ee1f235d70d64f89548c2a3d5fa0ba5f63ef14ff506cb88e51b21431ad5cc/) |
| ✅ | 2026/05/27 | 1-0 | [testims](https://ws.tsl.rocks/corp/a46ccc5ddf1ec32b5b216fd67e56ab142ed460b1eff91f38415a3bd14c0492cf/) |
| ✅ | 2026/05/27 | 1-0 | [testims](https://ws.tsl.rocks/corp/a46ccc5ddf1ec32b5b216fd67e56ab142ed460b1eff91f38415a3bd14c0492cf/) |
| ✅ | 2026/05/22 | 1-0 | [testims](https://ws.tsl.rocks/corp/a0b72743251928750111e2ca863ecdefa12e3cef87d010438a0f36f7186dc54a/) |
| ✅ | 2026/05/22 | 1-0 | [testims](https://ws.tsl.rocks/corp/a0b72743251928750111e2ca863ecdefa12e3cef87d010438a0f36f7186dc54a/) |
| ✅ | 2026/05/17 | 1-0 | [testims](https://ws.tsl.rocks/corp/2514c72973f02a85524c6d1714c123a1c26602e324e452b0010b13fbe854a458/) |
| ✅ | 2026/05/17 | 1-0 | [testims](https://ws.tsl.rocks/corp/2514c72973f02a85524c6d1714c123a1c26602e324e452b0010b13fbe854a458/) |
| ✅ | 2026/05/11 | 1-0 | [testims](https://ws.tsl.rocks/corp/c0796cc17a9d12fa896e87090cfce730e3b9b88b7e731e6aa31cca6c51b9e733/) |
| ✅ | 2026/05/11 | 1-0 | [testims](https://ws.tsl.rocks/corp/c0796cc17a9d12fa896e87090cfce730e3b9b88b7e731e6aa31cca6c51b9e733/) |
| ✅ | 2026/05/06 | 1-0 | [testims](https://ws.tsl.rocks/corp/0be554950748ff69dda2f0846b842c3f9d7d236fa3175187c9571010ce9fbcb3/) |
| ✅ | 2026/05/06 | 1-0 | [testims](https://ws.tsl.rocks/corp/0be554950748ff69dda2f0846b842c3f9d7d236fa3175187c9571010ce9fbcb3/) |
| ✅ | 2026/05/01 | 1-0 | [testims](https://ws.tsl.rocks/corp/fb8469fdff605824ee8ba4dff33da6ac55e475c80dc7892d745eb3f8c41699ea/) |
| ✅ | 2026/05/01 | 4-0 | [Тартария](https://ws.tsl.rocks/corp/fd6366ca6eb6845a94559e3ce702b79f718a80a7c32022540ab3661b552e9416/) |
| ✅ | 2026/04/26 | 1-0 | [testims](https://ws.tsl.rocks/corp/217f313de756edf263f374099c9bab37b99c9bf8320ba9a11348ff28fc4d5fc0/) |
| ✅ | 2026/04/26 | 1-0 | [testims](https://ws.tsl.rocks/corp/217f313de756edf263f374099c9bab37b99c9bf8320ba9a11348ff28fc4d5fc0/) |
| ✅ | 2026/04/21 | 1-0 | [testims](https://ws.tsl.rocks/corp/734e8a0ee63416fb1683ffb0cf186696a3c9ef6258dc7a2f0db43236497cf28a/) |
| ✅ | 2026/04/21 | 1-0 | [testims](https://ws.tsl.rocks/corp/734e8a0ee63416fb1683ffb0cf186696a3c9ef6258dc7a2f0db43236497cf28a/) |
| ✅ | 2026/04/16 | 1-0 | [testims](https://ws.tsl.rocks/corp/150fc3901e5682ea4853e174000989bd932e0246f14a44f04df40cb0e0136f1f/) |
| ✅ | 2026/04/16 | 1-0 | [testims](https://ws.tsl.rocks/corp/150fc3901e5682ea4853e174000989bd932e0246f14a44f04df40cb0e0136f1f/) |
| ✅ | 2026/04/11 | 1-0 | [testims](https://ws.tsl.rocks/corp/28b92bd744378e6c6b9a6fe912ed8bf05c8e6e6e4e1c61c086cca1e264ab55cc/) |
| ✅ | 2026/04/11 | 1-0 | [testims](https://ws.tsl.rocks/corp/28b92bd744378e6c6b9a6fe912ed8bf05c8e6e6e4e1c61c086cca1e264ab55cc/) |
| ✅ | 2026/04/06 | 1-0 | [testims](https://ws.tsl.rocks/corp/799654851eaef8e8d356ebe029c289611c4eff5a808f28a38a4dcad00cf5928f/) |
| ✅ | 2026/04/06 | 1-0 | [testims](https://ws.tsl.rocks/corp/799654851eaef8e8d356ebe029c289611c4eff5a808f28a38a4dcad00cf5928f/) |
| ✅ | 2026/04/01 | 1-0 | [testims](https://ws.tsl.rocks/corp/ed5d3a72160068f6f1843eb6e1d206be25e8e4a0d3ff4ad13851aaf8116ae1b9/) |
| ✅ | 2026/04/01 | 1-0 | [testims](https://ws.tsl.rocks/corp/ed5d3a72160068f6f1843eb6e1d206be25e8e4a0d3ff4ad13851aaf8116ae1b9/) |
| ✅ | 2026/03/27 | 1-0 | [testims](https://ws.tsl.rocks/corp/5c2909105a7ffd73239dca5ad842e06e4b0fbc18de7e022531dc1b633368ef40/) |
| ✅ | 2026/03/27 | 1-0 | [testims](https://ws.tsl.rocks/corp/5c2909105a7ffd73239dca5ad842e06e4b0fbc18de7e022531dc1b633368ef40/) |
| ✅ | 2026/03/22 | 1-0 | [testims](https://ws.tsl.rocks/corp/c378a02ee407fe8e5115f568ec691ef3aa9e5c2dcb912c8fa30b67ce78f456cb/) |
| ✅ | 2026/03/22 | 1-0 | [testims](https://ws.tsl.rocks/corp/dd88d37f57dd18d290d69626be9a1f6b065a32851705dd294b12ab20785b75b3/) |
| ✅ | 2026/03/16 | 1-0 | [testims](https://ws.tsl.rocks/corp/b1f1498a9ec98d148faa95b96e2baecb3539019a39bfaf8ce759a8bfd5ef59e8/) |
| ✅ | 2026/03/16 | 1-0 | [testims](https://ws.tsl.rocks/corp/7b546715e0520386ce18eb5f648e6ca36ad0d193821bfaf773d596f41a1a1f61/) |
| ❌ | 2025/12/15 | 0-3 | [九州·白星](https://ws.tsl.rocks/corp/1ece3c742f5a63f10019098583abc17ef0a392394933e56e5c657f4f0b920820/) |
| ↔️ | 2025/12/06 | 0-0 | [WSC](https://ws.tsl.rocks/corp/77c9701bf78f949dd4c0564f6c475f681f96454f99a253d8cbcd88a4755e2c6c/) |

---
Corporation ID: 49560c57406a9c76f00beab7cdbacba9ac9f781243bd9d30d3db9fb112bad738

[Hades' Star](https://www.hadesstar.com)
<script src="/assets/localtime.js"></script>
<div>
  Last updated: <span class="last-updated-date" data-unix-time="1796661699"></span>
</div>