```js
const params = {
	latitude: 43.7064,
	longitude: -79.3986,
	daily: ["temperature_2m_max", "temperature_2m_min", "sunshine_duration", "wind_gusts_10m_max"],
	hourly: ["temperature_2m", "rain", "snowfall", "showers", "snow_depth", "visibility", "wind_speed_10m", "evapotranspiration", "soil_temperature_0cm", "soil_temperature_6cm", "soil_temperature_18cm", "soil_temperature_54cm", "soil_moisture_0_to_1cm", "soil_moisture_1_to_3cm", "soil_moisture_3_to_9cm", "soil_moisture_27_to_81cm", "soil_moisture_9_to_27cm", "wind_speed_80m", "wind_speed_120m", "wind_speed_180m", "wind_direction_80m", "wind_direction_10m", "wind_direction_120m", "wind_direction_180m", "wind_gusts_10m", "temperature_80m", "temperature_120m", "temperature_180m", "cloud_cover", "precipitation", "precipitation_probability"],
	current: ["wind_speed_10m", "wind_direction_10m", "wind_gusts_10m"],
	timezone: "auto",
};
const url = "https://api.open-meteo.com/v1/forecast";

const query = new URLSearchParams({
  latitude: String(params.latitude),
  longitude: String(params.longitude),
  hourly: params.hourly.join(","),
  daily: params.daily.join(","),
  current: params.current.join(","),
  timezone: params.timezone
});
const responses = [await fetch(`${url}?${query.toString()}`).then((r) => r.json())];

// Process first location. Add a for-loop for multiple locations or weather models
const response = responses[0];

// Attributes for timezone and location
const latitude = response.latitude;
const longitude = response.longitude;
const elevation = response.elevation;
const timezone = response.timezone;
const timezoneAbbreviation = response.timezone_abbreviation;
const utcOffsetSeconds = response.utc_offset_seconds;

console.log(
	`\nCoordinates: ${latitude}°N ${longitude}°E`,
	`\nElevation: ${elevation}m asl`,
	`\nTimezone: ${timezone} ${timezoneAbbreviation}`,
	`\nTimezone difference to GMT+0: ${utcOffsetSeconds}s`,
);

const current = response.current;
const hourly = response.hourly;
const daily = response.daily;

// Note: The order of weather variables in the URL query and the indices below need to match!
const weatherData = {
	current: {
			time: new Date(current.time),
			wind_speed_10m: current.wind_speed_10m,
			wind_direction_10m: current.wind_direction_10m,
			wind_gusts_10m: current.wind_gusts_10m,
		},
		hourly: {
			time: hourly.time.map((t) => new Date(t)),
			temperature_2m: hourly.temperature_2m,
			rain: hourly.rain,
			snowfall: hourly.snowfall,
			showers: hourly.showers,
			snow_depth: hourly.snow_depth,
			visibility: hourly.visibility,
			wind_speed_10m: hourly.wind_speed_10m,
			evapotranspiration: hourly.evapotranspiration,
			soil_temperature_0cm: hourly.soil_temperature_0cm,
			soil_temperature_6cm: hourly.soil_temperature_6cm,
			soil_temperature_18cm: hourly.soil_temperature_18cm,
			soil_temperature_54cm: hourly.soil_temperature_54cm,
			soil_moisture_0_to_1cm: hourly.soil_moisture_0_to_1cm,
			soil_moisture_1_to_3cm: hourly.soil_moisture_1_to_3cm,
			soil_moisture_3_to_9cm: hourly.soil_moisture_3_to_9cm,
			soil_moisture_27_to_81cm: hourly.soil_moisture_27_to_81cm,
			soil_moisture_9_to_27cm: hourly.soil_moisture_9_to_27cm,
			wind_speed_80m: hourly.wind_speed_80m,
			wind_speed_120m: hourly.wind_speed_120m,
			wind_speed_180m: hourly.wind_speed_180m,
			wind_direction_80m: hourly.wind_direction_80m,
			wind_direction_10m: hourly.wind_direction_10m,
			wind_direction_120m: hourly.wind_direction_120m,
			wind_direction_180m: hourly.wind_direction_180m,
			wind_gusts_10m: hourly.wind_gusts_10m,
			temperature_80m: hourly.temperature_80m,
			temperature_120m: hourly.temperature_120m,
			temperature_180m: hourly.temperature_180m,
			cloud_cover: hourly.cloud_cover,
			precipitation: hourly.precipitation,
			precipitation_probability: hourly.precipitation_probability,
		},
		daily: {
			time: daily.time.map((t) => new Date(t)),
			temperature_2m_max: daily.temperature_2m_max,
			temperature_2m_min: daily.temperature_2m_min,
			sunshine_duration: daily.sunshine_duration,
			wind_gusts_10m_max: daily.wind_gusts_10m_max,
		},
	};

const dailyTemperatureSeriesC = weatherData.daily.time.flatMap((time, i) => [
	{date: time, series: "High", value: weatherData.daily.temperature_2m_max?.[i]},
	{date: time, series: "Low", value: weatherData.daily.temperature_2m_min?.[i]}
]).filter((d) => Number.isFinite(d.value));

const gddBaseTemp = 2;
let gddMode = "smart";
let selectedCrop = null;
let selectedBaseTemp = null;
const collapsedCropRows = 3;
let cropPickerResizeBound = false;

const cropProfiles = {
	Artichoke: {emoji: "🥬", water: "every 3–4 days (consistent moisture especially in heat)", harvest: "20–28 weeks"},
	Asparagus: {emoji: "🌿", water: "every 3–4 days while establishing", harvest: "2–3 years before first harvest"},
	Basil: {emoji: "🌿", water: "every 2–3 days (keep soil consistently moist but not soggy)", harvest: "Harvest leaves after 60 days"},
	Beans: {emoji: "🫘", water: "every 2–3 days", harvest: "50–60 days"},
	Beet: {emoji: "🫜", water: "every 3–4 days", harvest: "50–70 days"},
	Broccoli: {emoji: "🥦", water: "every 2–3 days", harvest: "60–80 days"},
	Cabbage: {emoji: "🥬", water: "every 2–3 days", harvest: "80–120 days"},
	Carrot: {emoji: "🥕", water: "every 2–3 days (soil must stay evenly moist)", harvest: "60–80 days"},
	Cauliflower: {emoji: "🥦", water: "every 2–3 days (keep soil evenly moist)", harvest: "75–100 days"},
	Canola: {emoji: "🌼", water: "about once per week", harvest: "90–120 days"},
	Corn: {emoji: "🌽", water: "every 2–3 days during active growth", harvest: "70–100 days"},
	Cucumber: {emoji: "🥒", water: "every 1–2 days (very water-demanding)", harvest: "50–70 days"},
	Eggplant: {emoji: "🍆", water: "every 2–3 days", harvest: "70–90 days"},
	Kale: {emoji: "🥬", water: "every 2–3 days (keep soil moist)", harvest: "30–95 days (depends on leaf size or type)"},
	Lavender: {emoji: "🪻", water: "every 7–10 days", harvest: "after 2–3 years"},
	Lettuce: {emoji: "🥬", water: "every 1–2 days (shallow roots, soil should stay consistently moist)", harvest: "30–60 days"},
	Melon: {emoji: "🍈", water: "every 2–3 days (consistent moisture needed)", harvest: "70–90 days"},
	Mint: {emoji: "🌿", water: "every 2–3 days (keep soil moist)", harvest: "60 days"},
	Onion: {emoji: "🧅", water: "every 3–4 days", harvest: "90–120 days"},
	Pea: {emoji: "🫛", water: "every 2–3 days", harvest: "55–70 days"},
	Pepper: {emoji: "🌶️", water: "every 2–3 days", harvest: "70–90 days"},
	Potatoes: {emoji: "🥔", water: "every 3–4 days", harvest: "80–120 days"},
	Pumpkin: {emoji: "🎃", water: "every 2–3 days", harvest: "90–120 days"},
	Radish: {emoji: "🥕", water: "every 1–2 days (soil moist)", harvest: "20–35 days"},
	Rosemary: {emoji: "🌿", water: "every 7–10 days (well‑drained soil)", harvest: "harvest leaves continuously after 8–10 weeks"},
	Spinach: {emoji: "🥬", water: "every 1–2 days", harvest: "30–45 days"},
	"Sweet Potato": {emoji: "🍠", water: "every 3–4 days", harvest: "90–120 days"},
	Tomatoes: {emoji: "🍅", water: "every 2–3 days, deep watering", harvest: "70–90 days"},
	Watermelon: {emoji: "🍉", water: "every 2–3 days", harvest: "80–100 days"},
	Wheat: {emoji: "🌾", water: "about once per week", harvest: "120–150 days"},
	Zucchini: {emoji: "🥒", water: "every 2–3 days (soil moist)", harvest: "50–70 days"},
	Strawberry: {emoji: "🍓", water: "every 1–2 days", harvest: "60–90 days for first harvest"},
	Apple: {emoji: "🍎", water: "deep watering once per week (young trees twice per week)", harvest: "3–5 years"},
	Pear: {emoji: "🍐", water: "once per week", harvest: "3–6 years"},
	Peach: {emoji: "🍑", water: "once per week", harvest: "3–4 years"},
	Cherry: {emoji: "🍒", water: "once per week", harvest: "3–5 years"},
	Blueberry: {emoji: "🫐", water: "every 2–3 days (needs consistently moist acidic soil)", harvest: "2–3 years"},
	Grape: {emoji: "🍇", water: "every 4–7 days depending on heat", harvest: "2–3 years"},
	Tulip: {emoji: "🌷", water: "every 3–4 days while growing", harvest: "spring flowering after fall planting (~6–7 months)"},
	Rose: {emoji: "🌹", water: "every 2–3 days (deep watering)", harvest: "first blooms in ~6–8 weeks"},
	Sunflower: {emoji: "🌻", water: "every 2–3 days", harvest: "70–100 days"},
	Marigold: {emoji: "🌼", water: "every 3–4 days", harvest: "45–60 days"}
};

const germinationProfiles = {
	Artichoke: {min: 21, optimalMin: 21, optimalMax: 24},
	Asparagus: {min: 15, optimalMin: 15, optimalMax: 30},
	Basil: {min: 18, optimalMin: 18, optimalMax: 30},
	Beans: {min: 15, optimalMin: 15, optimalMax: 30},
	Beet: {min: 10, optimalMin: 10, optimalMax: 30},
	Broccoli: {min: 7, optimalMin: 7, optimalMax: 30},
	Cabbage: {min: 7, optimalMin: 7, optimalMax: 35},
	Carrot: {min: 7, optimalMin: 7, optimalMax: 30},
	Cauliflower: {min: 7, optimalMin: 7, optimalMax: 30},
	Corn: {min: 15, optimalMin: 15, optimalMax: 35},
	Cucumber: {min: 15, optimalMin: 15, optimalMax: 35},
	Eggplant: {min: 24, optimalMin: 24, optimalMax: 32},
	Cherry: {min: 18, optimalMin: 18, optimalMax: 30},
	Kale: {min: 7, optimalMin: 7, optimalMax: 24},
	Lavender: {min: 18, optimalMin: 18, optimalMax: 21},
	Lettuce: {min: 5, optimalMin: 5, optimalMax: 27},
	Melon: {min: 24, optimalMin: 24, optimalMax: 35},
	Mint: {min: 20, optimalMin: 20, optimalMax: 24},
	Onion: {min: 10, optimalMin: 10, optimalMax: 35},
	Pea: {min: 5, optimalMin: 5, optimalMax: 24},
	Pepper: {min: 15, optimalMin: 15, optimalMax: 35},
	Pumpkin: {min: 21, optimalMin: 21, optimalMax: 32},
	Radish: {min: 7, optimalMin: 7, optimalMax: 32},
	Rosemary: {min: 27, optimalMin: 27, optimalMax: 32},
	Spinach: {min: 7, optimalMin: 7, optimalMax: 24},
	Tomatoes: {min: 15, optimalMin: 15, optimalMax: 30},
	Watermelon: {min: 21, optimalMin: 21, optimalMax: 35},
	Zucchini: {min: 21, optimalMin: 21, optimalMax: 35},
	Wheat: {min: 4, optimalMin: 4, optimalMax: 10},
	Potatoes: {min: 7, optimalMin: 7, optimalMax: 13},
	"Sweet Potato": {min: 21, optimalMin: 21, optimalMax: 26},
	Strawberry: {min: 15, optimalMin: 15, optimalMax: 25},
	Apple: {min: 18, optimalMin: 18, optimalMax: 24},
	Pear: {min: 18, optimalMin: 18, optimalMax: 24},
	Peach: {min: 18, optimalMin: 18, optimalMax: 24},
	Blueberry: {min: 18, optimalMin: 18, optimalMax: 24},
	Grape: {min: 18, optimalMin: 18, optimalMax: 24},
	Tulip: {min: 5, optimalMin: 5, optimalMax: 10},
	Rose: {min: 18, optimalMin: 18, optimalMax: 24},
	Sunflower: {min: 15, optimalMin: 15, optimalMax: 22},
	Marigold: {min: 18, optimalMin: 18, optimalMax: 25}
};

const germinationStatusLevels = [
	{id: "too-cool", text: "Soil is still too cool for reliable germination."},
	{id: "slow", text: "Seeds can germinate, but sprouting may be slow."},
	{id: "ideal", text: "Soil temperature is ideal for germination."},
	{id: "warm", text: "Soil is warm; seeds should sprout quickly with proper moisture."}
];

const gddStatusLevels = [
	{id: "cold", max: 50, text: "Soil is still cold. Most warm-season crops should not be planted yet. Cold-tolerant crops like spinach or lettuce may be started.", color: "#4f3a2d"},
	{id: "early", max: 150, text: "Early growing conditions. Cool-season crops such as lettuce, peas, and radishes can grow well now. Expect early seedlings to establish roots.", color: "#674c39"},
	{id: "active", max: 400, text: "Good conditions for active plant growth. Crops like carrots, beets, and leafy greens develop steadily. Most plants need watering every 2–3 days depending on rainfall.", color: "#826046"},
	{id: "strong", max: 800, text: "Strong growing conditions. Tomatoes, cucumbers, and beans begin rapid development. Many vegetable crops are midway through their growth cycle.", color: "#9d7450"},
	{id: "late", max: 1200, text: "Late growth stage for many crops. Early vegetables may be ready for harvest. Monitor soil moisture and water consistently during warm days.", color: "#b7895c"},
	{id: "high", max: Infinity, text: "High accumulated heat. Fast-growing crops may already be mature. Watch for heat stress and increase watering frequency.", color: "#d39f70"}
];

const cropGDDTargets = {
	Carrot: 900,
	Lettuce: 600,
	Tomatoes: 1600,
	Corn: 1500
};

function gddDescription(value) {
	if (!Number.isFinite(value)) {
		return "Enter a base temperature and calculate GDD to see crop growth insights.";
	}

	if (value < 50) {
		return "Soil is still cold. Most warm-season crops should not be planted yet. Cold-tolerant crops like spinach or lettuce may be started.";
	}

	if (value < 150) {
		return "Early growing conditions. Cool-season crops such as lettuce, peas, and radishes can grow well now. Expect early seedlings to establish roots.";
	}

	if (value < 400) {
		return "Good conditions for active plant growth. Crops like carrots, beets, and leafy greens develop steadily. Most plants need watering every 2–3 days depending on rainfall.";
	}

	if (value < 800) {
		return "Strong growing conditions. Tomatoes, cucumbers, and beans begin rapid development. Many vegetable crops are midway through their growth cycle.";
	}

	if (value < 1200) {
		return "Late growth stage for many crops. Early vegetables may be ready for harvest. Monitor soil moisture and water consistently during warm days.";
	}

	return "High accumulated heat. Fast-growing crops may already be mature. Watch for heat stress and increase watering frequency.";
}

function getGddStatus(value) {
	if (!Number.isFinite(value)) return null;
	return gddStatusLevels.find((status) => value < status.max) ?? null;
}

function checkGermination(crop, soilTemp) {
	const profile = germinationProfiles[crop];
	if (!profile || !Number.isFinite(soilTemp)) return "";
	if (soilTemp < profile.min) return germinationStatusLevels[0].text;
	if (soilTemp < profile.optimalMin) return germinationStatusLevels[1].text;
	if (soilTemp <= profile.optimalMax) return germinationStatusLevels[2].text;
	return germinationStatusLevels[3].text;
}

function getGerminationStatus(crop, soilTemp) {
	const profile = germinationProfiles[crop];
	if (!profile || !Number.isFinite(soilTemp)) return null;
	if (soilTemp < profile.min) return germinationStatusLevels[0];
	if (soilTemp < profile.optimalMin) return germinationStatusLevels[1];
	if (soilTemp <= profile.optimalMax) return germinationStatusLevels[2];
	return germinationStatusLevels[3];
}

function checkGrowth(crop, gdd) {
	const target = cropGDDTargets[crop];
	if (!Number.isFinite(gdd) || !Number.isFinite(target)) return "";
	const progress = gdd / target;
	if (progress < 0.25) return "Plants are in early growth.";
	if (progress < 0.6) return "Plants should be developing steadily.";
	if (progress < 1) return "Plants are approaching maturity.";
	return "Harvest time may be approaching.";
}

function smartGddAdvice(gdd, crop, baseTemp, soilTemp) {
	if (!crop || !Number.isFinite(baseTemp)) {
		return "";
	}
	const profile = cropProfiles[crop];
	const germinationText = checkGermination(crop, soilTemp);
	const growthText = checkGrowth(crop, gdd);
	const waterText = profile?.water ? `Try watering about ${profile.water} to keep the soil comfortably moist.` : "";
	const harvestText = profile?.harvest ? `Harvesting it would usually take ${profile.harvest}.` : "";
	return [germinationText, growthText, waterText, harvestText].filter(Boolean).join(" ");
}

/* Here I learned how to create tabs in JavaScript: https://www.w3schools.com/howto/howto_js_tabs.asp */
function openGDDTabs(evt, tabName) {
	const tabcontent = document.getElementsByClassName("tabcontent");
	for (let i = 0; i < tabcontent.length; i++) {
		tabcontent[i].style.display = "none";
	}

	const tablinks = document.getElementsByClassName("tablinks");
	for (let i = 0; i < tablinks.length; i++) {
		tablinks[i].className = tablinks[i].className.replace(" active", "");
	}

	const activePanel = document.getElementById(tabName);
	if (activePanel) activePanel.style.display = "block";

	const activeButton = evt?.currentTarget ?? document.querySelector(`.tablinks[data-tab="${tabName}"]`);
	if (activeButton) activeButton.className += " active";

	if (tabName === "Smart") {
		requestAnimationFrame(() => syncCropPickerState());
	}

	gddMode = tabName === "Smart" ? "smart" : "manual";
	const baseTempLabel = document.getElementById("selectedBaseTemp");
	const plantingAdvice = document.getElementById("plantingAdvice");
	if (gddMode === "manual") {
		if (baseTempLabel) baseTempLabel.style.display = "none";
		if (plantingAdvice) plantingAdvice.style.display = "block";
		syncGerminationLegend(null);
		document.getElementById("userInput")?.focus();
		const manualValue = parseFloat(document.getElementById("userInput")?.value);
		if (!Number.isFinite(manualValue)) {
			if (plantingAdvice) {
				plantingAdvice.textContent = "Enter a base temperature and calculate GDD to see crop growth insights.";
			}
			document.getElementById("dailyGddValue").textContent = `-- GDD`;
			document.getElementById("yearlyGddValue").textContent = `-- GDD`;
		}
	} else {
		if (baseTempLabel) baseTempLabel.style.display = "block";
		if (!Number.isFinite(selectedBaseTemp)) {
			if (baseTempLabel) {
				baseTempLabel.textContent = "Select a crop to calculate.";
			}
			if (plantingAdvice) plantingAdvice.style.display = "none";
			syncGerminationLegend(null);
			document.getElementById("dailyGddValue").textContent = `-- GDD`;
			document.getElementById("yearlyGddValue").textContent = `-- GDD`;
		} else {
			if (plantingAdvice) plantingAdvice.style.display = "none";
			calculate(0, selectedBaseTemp);
		}
	}
}

function setCropBaseTemp(crop, value) {
	selectedCrop = crop;
	selectedBaseTemp = value;
	document.querySelectorAll(".crop-button").forEach((button) => {
		button.classList.toggle("active", button.dataset.crop === crop);
	});
	calculate(0, value);
}

function getCollapsedCropGridHeight() {
	const cropGrid = gddCalculator?.querySelector(".crop-grid");
	const cropButton = gddCalculator?.querySelector(".crop-button");
	if (!cropGrid || !cropButton) return 0;
	const buttonHeight = Math.max(cropButton.getBoundingClientRect().height, 40);
	const gridStyles = globalThis.getComputedStyle(cropGrid);
	const gapValue = gridStyles.rowGap !== "normal" ? gridStyles.rowGap : gridStyles.gap;
	const gap = Number.parseFloat(gapValue) || 0;
	return (buttonHeight * collapsedCropRows) + (gap * (collapsedCropRows - 1));
}

function syncCropPickerState() {
	const cropPicker = gddCalculator?.querySelector(".crop-picker");
	const cropGrid = gddCalculator?.querySelector(".crop-grid");
	const toggleButton = gddCalculator?.querySelector(".crop-toggle");
	if (!cropPicker || !cropGrid || !toggleButton) return;

	const collapsedHeight = getCollapsedCropGridHeight();
	if (!collapsedHeight) return;
	cropPicker.style.setProperty("--crop-grid-collapsed-height", `${collapsedHeight}px`);

	const isOverflowing = cropGrid.scrollHeight > collapsedHeight + 1;
	toggleButton.hidden = !isOverflowing;

	if (!isOverflowing) {
		cropPicker.dataset.expanded = "false";
		toggleButton.setAttribute("aria-expanded", "false");
		return;
	}

	if (!cropPicker.dataset.expanded) {
		cropPicker.dataset.expanded = "false";
	}

	const isExpanded = cropPicker.dataset.expanded === "true";
	toggleButton.textContent = isExpanded ? "Show less" : "Show all";
	toggleButton.setAttribute("aria-expanded", String(isExpanded));
}

function toggleCropGrid() {
	const cropPicker = gddCalculator?.querySelector(".crop-picker");
	if (!cropPicker) return;
	const isExpanded = cropPicker.dataset.expanded === "true";
	cropPicker.dataset.expanded = String(!isExpanded);
	syncCropPickerState();
}

function syncSecondaryToggleLabel(detailsElement) {
	const summary = detailsElement?.querySelector("summary");
	if (!summary) return;
	summary.textContent = detailsElement.open ? "Show less" : "Show all";
}

function syncGerminationLegend(gddValue = null) {
	const legend = document.getElementById("germinationLegend");
	if (!legend) return;
	const activeStatus = getGddStatus(gddValue);
	legend.classList.toggle("has-active", Boolean(activeStatus));
	legend.querySelectorAll(".germination-key-item").forEach((item) => {
		item.classList.toggle("active", item.dataset.status === activeStatus?.id);
	});
}

function getBaseTemp() {
	if (gddMode === "smart") return selectedBaseTemp;
	return parseFloat(document.getElementById("userInput").value);
}

function calculate(i, overrideBaseTemp = null) {
	const baseTemp = Number.isFinite(overrideBaseTemp) ? overrideBaseTemp : getBaseTemp();
	const baseTempLabel = document.getElementById("selectedBaseTemp");
	const plantingAdvice = document.getElementById("plantingAdvice");
	if (!Number.isFinite(baseTemp)) {
		if (baseTempLabel) {
			baseTempLabel.style.display = gddMode === "smart" ? "block" : "none";
			baseTempLabel.textContent = gddMode === "smart" ? "Select a crop to calculate." : "";
		}
		if (plantingAdvice) {
			plantingAdvice.style.display = gddMode === "smart" ? "none" : "block";
			plantingAdvice.textContent = gddMode === "smart"
				? "Select a crop to calculate."
				: "Enter the base temperature, then click Calculate.";
		}
		syncGerminationLegend(null);
		document.getElementById("dailyGddValue").textContent = `-- GDD`;
		document.getElementById("yearlyGddValue").textContent = `-- GDD`;
		return;
	}
	const dailyValues = weatherData.daily.time.map((date, dayIndex) => {
		const highC = weatherData.daily.temperature_2m_max?.[dayIndex];
		const lowC = weatherData.daily.temperature_2m_min?.[dayIndex];
		if (!Number.isFinite(highC) || !Number.isFinite(lowC)) return null;
		return {date, value: Math.max(((highC + lowC) / 2) - baseTemp, 0)};
	}).filter((d) => Number.isFinite(d.value));

	const dailyValue = dailyValues[i]?.value ?? null;
	const now = new Date();
	const gddToDate = dailyValues
		.filter((d) => d.date <= now)
		.reduce((sum, d) => sum + d.value, 0);
	const targetYear = dailyValues[i]?.date?.getFullYear?.() ?? null;
	const yearlyValue = targetYear == null
		? null
		: dailyValues
			.filter((d) => d.date.getFullYear() === targetYear)
			.reduce((sum, d) => sum + d.value, 0);

	const displayDaily = Number.isFinite(dailyValue) ? dailyValue.toFixed(2) : "--";
	const displayYearly = Number.isFinite(yearlyValue) ? yearlyValue.toFixed(2) : "--";

	if (baseTempLabel) {
		baseTempLabel.style.display = "block";
	}
	if (plantingAdvice) {
		plantingAdvice.style.display = gddMode === "manual" ? "block" : "none";
	}
	if (baseTempLabel) {
		if (gddMode === "smart" && selectedCrop) {
			const profile = cropProfiles[selectedCrop];
			const emoji = profile?.emoji ? `${profile.emoji} ` : "";
			const latestIndex = weatherData.hourly.time.length - 1;
			const soilTemp = weatherData.hourly.soil_temperature_0cm?.[latestIndex];
			const soilTempText = Number.isFinite(soilTemp) ? `Soil Temp ${soilTemp.toFixed(1)}°C.` : "";
			const smartAdvice = smartGddAdvice(gddToDate, selectedCrop, baseTemp, soilTemp);
			baseTempLabel.textContent = smartAdvice
				? `${emoji}${selectedCrop} | ${smartAdvice}`.trim()
				: `${emoji}${selectedCrop} | Base Temp ${baseTemp.toFixed(1)}°C. ${soilTempText}`.trim();
		} else {
			baseTempLabel.textContent = `Base Temp ${baseTemp.toFixed(1)}°C`;
		}
	}
	syncGerminationLegend(dailyValue);
	if (plantingAdvice) {
		plantingAdvice.textContent = gddDescription(dailyValue);
	}
	document.getElementById("dailyGddValue").textContent = `${displayDaily} GDD`;
	document.getElementById("yearlyGddValue").textContent = `${displayYearly} GDD`;
}
globalThis.calculate = calculate;
globalThis.openGDDTabs = openGDDTabs;
globalThis.setCropBaseTemp = setCropBaseTemp;
globalThis.toggleCropGrid = toggleCropGrid;
globalThis.syncSecondaryToggleLabel = syncSecondaryToggleLabel;

const germinationLegend = html`<div id="germinationLegend" class="germination-key" aria-label="GDD status key">
	${gddStatusLevels.map((status) => html`<div
		class="germination-key-item"
		data-status=${status.id}
		aria-label=${status.text}
		title=${status.text}
		style=${`--germination-key-color: ${status.color};`}
	></div>`)}
</div>`;

const gddCalculator = html`<div class="gdd-calculator">
	<div class="tab" role="tablist">
		<button class="tablinks poppins-bold active" type="button" data-tab="Smart" onclick="openGDDTabs(event, 'Smart')">Smart Input</button>
		<button class="tablinks poppins-bold" type="button" data-tab="Manual" onclick="openGDDTabs(event, 'Manual')">Manual Input</button>
	</div>
	<div id="Manual" class="tabcontent">
		<div class="gdd-input-row">
			<input type="number" id="userInput" placeholder="Enter base temp (°C)">
			<button class="gdd-action-button" onclick="calculate(0)">Calculate</button>
		</div>
	</div>
	<div id="Smart" class="tabcontent" style="display:block;">
		<div class="crop-picker" data-expanded="false">
			<div class="crop-grid">
				<button class="crop-button" type="button" data-crop="Lettuce" onclick="setCropBaseTemp('Lettuce', 4.5)">🥬 Lettuce</button>
				<button class="crop-button" type="button" data-crop="Wheat" onclick="setCropBaseTemp('Wheat', 4.7)">🌾 Wheat</button>
				<button class="crop-button" type="button" data-crop="Corn" onclick="setCropBaseTemp('Corn', 10.0)">🌽 Corn</button>
				<button class="crop-button" type="button" data-crop="Beans" onclick="setCropBaseTemp('Beans', 10.0)">🫘 Beans</button>
				<button class="crop-button" type="button" data-crop="Potatoes" onclick="setCropBaseTemp('Potatoes', 7.0)">🥔 Potatoes</button>
				<button class="crop-button" type="button" data-crop="Tomatoes" onclick="setCropBaseTemp('Tomatoes', 10.0)">🍅 Tomatoes</button>
				<button class="crop-button" type="button" data-crop="Asparagus" onclick="setCropBaseTemp('Asparagus', 10.0)">🌿 Asparagus</button>
				<button class="crop-button" type="button" data-crop="Artichoke" onclick="setCropBaseTemp('Artichoke', 7.0)">🥬 Artichoke</button>
				<button class="crop-button" type="button" data-crop="Basil" onclick="setCropBaseTemp('Basil', 10.0)">🌿 Basil</button>
				<button class="crop-button" type="button" data-crop="Cauliflower" onclick="setCropBaseTemp('Cauliflower', 5.0)">🥦 Cauliflower</button>
				<button class="crop-button" type="button" data-crop="Kale" onclick="setCropBaseTemp('Kale', 5.0)">🥬 Kale</button>
				<button class="crop-button" type="button" data-crop="Lavender" onclick="setCropBaseTemp('Lavender', 9.0)">🪻 Lavender</button>
				<button class="crop-button" type="button" data-crop="Melon" onclick="setCropBaseTemp('Melon', 10.0)">🍈 Melon</button>
				<button class="crop-button" type="button" data-crop="Mint" onclick="setCropBaseTemp('Mint', 5.0)">🌿 Mint</button>
				<button class="crop-button" type="button" data-crop="Radish" onclick="setCropBaseTemp('Radish', 5.0)">🥕 Radish</button>
				<button class="crop-button" type="button" data-crop="Rosemary" onclick="setCropBaseTemp('Rosemary', 10.0)">🌿 Rosemary</button>
				<button class="crop-button" type="button" data-crop="Zucchini" onclick="setCropBaseTemp('Zucchini', 10.0)">🥒 Zucchini</button>
				<button class="crop-button" type="button" data-crop="Pumpkin" onclick="setCropBaseTemp('Pumpkin', 10.0)">🎃 Pumpkin</button>
				<button class="crop-button" type="button" data-crop="Spinach" onclick="setCropBaseTemp('Spinach', 4.0)">🥬 Spinach</button>
				<button class="crop-button" type="button" data-crop="Onion" onclick="setCropBaseTemp('Onion', 5.0)">🧅 Onion</button>
				<button class="crop-button" type="button" data-crop="Broccoli" onclick="setCropBaseTemp('Broccoli', 5.0)">🥦 Broccoli</button>
				<button class="crop-button" type="button" data-crop="Cabbage" onclick="setCropBaseTemp('Cabbage', 5.0)">🥬 Cabbage</button>
				<button class="crop-button" type="button" data-crop="Carrot" onclick="setCropBaseTemp('Carrot', 5.5)">🥕 Carrot</button>
				<button class="crop-button" type="button" data-crop="Beet" onclick="setCropBaseTemp('Beet', 5.0)">🫜 Beet</button>
				<button class="crop-button" type="button" data-crop="Pea" onclick="setCropBaseTemp('Pea', 4.0)">🫛 Pea</button>
				<button class="crop-button" type="button" data-crop="Pepper" onclick="setCropBaseTemp('Pepper', 10.0)">🌶️ Pepper</button>
				<button class="crop-button" type="button" data-crop="Cucumber" onclick="setCropBaseTemp('Cucumber', 10.0)">🥒 Cucumber</button>
				<button class="crop-button" type="button" data-crop="Eggplant" onclick="setCropBaseTemp('Eggplant', 11.0)">🍆 Eggplant</button>
				<button class="crop-button" type="button" data-crop="Sweet Potato" onclick="setCropBaseTemp('Sweet Potato', 15.0)">🍠 Sweet Potato</button>
				<button class="crop-button" type="button" data-crop="Strawberry" onclick="setCropBaseTemp('Strawberry', 4.0)">🍓 Strawberry</button>
				<button class="crop-button" type="button" data-crop="Apple" onclick="setCropBaseTemp('Apple', 4.5)">🍎 Apple</button>
				<button class="crop-button" type="button" data-crop="Pear" onclick="setCropBaseTemp('Pear', 4.0)">🍐 Pear</button>
				<button class="crop-button" type="button" data-crop="Peach" onclick="setCropBaseTemp('Peach', 7.0)">🍑 Peach</button>
				<button class="crop-button" type="button" data-crop="Cherry" onclick="setCropBaseTemp('Cherry', 7.0)">🍒 Cherry</button>
				<button class="crop-button" type="button" data-crop="Blueberry" onclick="setCropBaseTemp('Blueberry', 5.0)">🫐 Blueberry</button>
				<button class="crop-button" type="button" data-crop="Grape" onclick="setCropBaseTemp('Grape', 10.0)">🍇 Grape</button>
				<button class="crop-button" type="button" data-crop="Watermelon" onclick="setCropBaseTemp('Watermelon', 10.0)">🍉 Watermelon</button>
				<button class="crop-button" type="button" data-crop="Tulip" onclick="setCropBaseTemp('Tulip', 4.0)">🌷 Tulip</button>
				<button class="crop-button" type="button" data-crop="Rose" onclick="setCropBaseTemp('Rose', 5.0)">🌹 Rose</button>
				<button class="crop-button" type="button" data-crop="Sunflower" onclick="setCropBaseTemp('Sunflower', 7.0)">🌻 Sunflower</button>
				<button class="crop-button" type="button" data-crop="Marigold" onclick="setCropBaseTemp('Marigold', 10.0)">🌼 Marigold</button>
			</div>
			<button class="crop-toggle poppins-semibold" type="button" onclick="toggleCropGrid()" aria-expanded="false" hidden>Show all</button>
		</div>
	</div>
	${germinationLegend}
	<p id="selectedBaseTemp" class="planting-advice">Select a crop to calculate.</p>
	<p id="plantingAdvice" class="planting-advice" style="display:none;"></p>
</div>`;

function initializeCropPicker() {
	syncCropPickerState();
	syncGerminationLegend(selectedCrop);
	if (!cropPickerResizeBound) {
		globalThis.addEventListener("resize", syncCropPickerState);
		cropPickerResizeBound = true;
	}
}

requestAnimationFrame(() => requestAnimationFrame(initializeCropPicker));

const gddDaily = weatherData.daily.time.map((date, i) => {
	const highC = weatherData.daily.temperature_2m_max?.[i];
	const lowC = weatherData.daily.temperature_2m_min?.[i];
	const meanC = Number.isFinite(highC) && Number.isFinite(lowC) ? (highC + lowC) / 2 : null;
	const gdd = Number.isFinite(meanC) ? Math.max(meanC - gddBaseTemp, 0) : null;
	return {date, highC, lowC, meanC, gdd};
}).filter((d) => Number.isFinite(d.gdd));

const gddToday = gddDaily[0]?.gdd ?? null;
const todayHighC = dailyTemperatureSeriesC.find((d) => d.series === "High")?.value ?? null;
const todayLowC = dailyTemperatureSeriesC.find((d) => d.series === "Low")?.value ?? null;
const highTemperatureSeriesC = dailyTemperatureSeriesC.filter((d) => d.series === "High");
const lowTemperatureSeriesC = dailyTemperatureSeriesC.filter((d) => d.series === "Low");
const dailyDateLabels = weatherData.daily.time.map((date) => ({
	date,
	label: date.toLocaleDateString(undefined, {month: "numeric", day: "numeric"})
}));
const dailyChartMin = -30;
const dailyChartMax = 30;
const dailyChartWidth = Math.max(weatherData.daily.time.length * 96, 672);
const dailyHighLowChart = Plot.plot({
	width: dailyChartWidth,
	height: 360,
	marginLeft: 36,
	marginRight: 36,
	marginTop: 40,
	marginBottom: 92,
	x: {axis: null},
	y: {axis: null, grid: false, domain: [dailyChartMin, dailyChartMax], ticks: [-30, -15, 0, 15, 30]},
	color: {legend: true, domain: ["High", "Low"], range: ["#868c3e", "#746452"]},
	marks: [
		Plot.line(dailyTemperatureSeriesC, {x: "date", y: "value", stroke: "series", curve: "catmull-rom"}),
		Plot.dot(dailyTemperatureSeriesC, {x: "date", y: "value", fill: "series", r: 3}),
		Plot.text(highTemperatureSeriesC, {
			x: "date",
			y: "value",
			text: (d) => `${formatValue(d.value)} °C`,
			fill: "series",
			fontSize: 16,
			fontWeight: 400,
			dy: -18,
			clip: false
		}),
		Plot.text(lowTemperatureSeriesC, {
			x: "date",
			y: "value",
			text: (d) => `${formatValue(d.value)} °C`,
			fill: "series",
			fontSize: 16,
			fontWeight: 600,
			dy: 16,
			clip: false
		}),
		Plot.text(dailyDateLabels, {
			x: "date",
			y: dailyChartMin + 4,
			text: "label",
			fill: "#000000",
			fontSize: 14,
			fontWeight: 400,
			dy: 24,
			clip: false
		}),
		Plot.ruleY([0], {stroke: "#7b7b7b"})
	]
});


console.log(
	`\nCurrent time: ${weatherData.current.time}\n`,
	`\nCurrent wind_speed_10m: ${weatherData.current.wind_speed_10m}`,
	`\nCurrent wind_direction_10m: ${weatherData.current.wind_direction_10m}`,
	`\nCurrent wind_gusts_10m: ${weatherData.current.wind_gusts_10m}`,
);
console.log("\nHourly data:\n", weatherData.hourly)
console.log("\nDaily data:\n", weatherData.daily)

function formatValue(value) {
	if (value == null) return "--";
	if (typeof value === "number") return Number.isFinite(value) ? value.toFixed(2) : "--";
	if (value instanceof Date) return value.toLocaleString();
	return String(value);
}

function unitForKey(key) {
	if (!key) return "";
	if (key.includes("temperature")) return "°C";
	if (key.includes("soil_moisture")) return "m3/m3";
	if (key.includes("wind_speed") || key.includes("wind_gusts")) return "km/h";
	if (key.includes("wind_direction")) return "°";
	if (key.includes("cloud_cover")) return "%";
	if (key.includes("precipitation_probability")) return "%";
	if (key.includes("precipitation") || key === "rain" || key === "showers" || key === "snowfall" || key === "snow_depth") return "mm";
	if (key.includes("visibility")) return "m";
	if (key.includes("sunshine_duration_daily_hours") || key.includes("sunshine_duration_weekly_hours")) return "h";
	if (key.includes("sunshine_duration")) return "s";
	if (key.includes("evapotranspiration")) return "mm";
	return "";
}

function formatMetricValue(key, value) {
	const base = formatValue(value);
	if (base === "--") return base;
	const unit = unitForKey(key);
	return unit ? `${base} ${unit}` : base;
}

function displayLabelForKey(key) {
	const labels = {
		rain: "Rain Amount",
		snowfall: "Snowfall",
		snow_depth: "Snow Depth",
		evapotranspiration: "Evapotranspiration",
		cloud_cover: "Daily Cloud Cover",
		cloud_cover_total: "Weekly Cloud Cover",
		precipitation_probability: "Precipitation Probability",
		sunshine_duration_daily_hours: "Daily Sunshine Duration",
		sunshine_duration_weekly_hours: "Weekly Sunshine Duration",
		wind_gusts_10m_max: "Wind Gust (10m Max)"
	};
	return labels[key] ?? key;
}

function toMetricLabel(key) {
	return key
		.replace(/_/g, " ")
		.replace(/\b\w/g, (ch) => ch.toUpperCase());
}

function averageForKeys(dataObject, keys) {
	const values = keys
		.map((key) => dataObject[key])
		.filter((value) => typeof value === "number" && Number.isFinite(value));
	if (!values.length) return null;
	return values.reduce((sum, value) => sum + value, 0) / values.length;
}

const primaryMetricGroups = [
	{
		title: "Temperature",
		keys: ["temperature_2m", "temperature_80m", "temperature_120m", "temperature_180m", "temperature_2m_max", "temperature_2m_min"],
		averageKeys: ["temperature_2m", "temperature_80m", "temperature_120m", "temperature_180m"],
		unit: "°C"
	},
	{
		title: "Soil Temperature",
		keys: ["soil_temperature_0cm", "soil_temperature_6cm", "soil_temperature_18cm", "soil_temperature_54cm"],
		averageKeys: ["soil_temperature_0cm", "soil_temperature_6cm", "soil_temperature_18cm", "soil_temperature_54cm"],
		unit: "°C"
	},
	{
		title: "Soil Moisture",
		keys: ["soil_moisture_0_to_1cm", "soil_moisture_1_to_3cm", "soil_moisture_3_to_9cm", "soil_moisture_9_to_27cm", "soil_moisture_27_to_81cm"],
		averageKeys: ["soil_moisture_0_to_1cm", "soil_moisture_1_to_3cm", "soil_moisture_3_to_9cm", "soil_moisture_9_to_27cm", "soil_moisture_27_to_81cm"],
		unit: "m3/m3"
	},
	{
		title: "Wind Direction",
		keys: ["wind_direction_10m", "wind_direction_80m", "wind_direction_120m", "wind_direction_180m"],
		averageKeys: ["wind_direction_10m", "wind_direction_80m", "wind_direction_120m", "wind_direction_180m"],
		unit: "°"
	},
	{
		title: "Wind Speed",
		keys: ["wind_speed_10m", "wind_speed_80m", "wind_speed_120m", "wind_speed_180m"],
		averageKeys: ["wind_speed_10m", "wind_speed_80m", "wind_speed_120m", "wind_speed_180m"],
		unit: "km/h"
	},
	{
		title: "Wind Gust",
		keys: ["wind_gusts_10m"],
		averageKeys: ["wind_gusts_10m"],
		unit: "km/h"
	},
	{
		title: "Precipitation",
		keys: ["precipitation"],
		averageKeys: ["precipitation"],
		unit: "mm"
	},
	{
		title: "Precipitation Probability",
		keys: ["precipitation_probability"],
		averageKeys: ["precipitation_probability"],
		unit: "%"
	},
	{
		title: "Daily Sunshine Duration",
		keys: ["sunshine_duration_daily_hours"],
		averageKeys: ["sunshine_duration_daily_hours"],
		unit: "h"
	},
	{
		title: "Cloud Cover",
		keys: ["cloud_cover"],
		averageKeys: ["cloud_cover"],
		unit: "%"
	}
];

function buildGroupedCards(title, dataObject, groups, timeValue = null, hourlyUpdateTime = null, includeRemaining = true) {
	const groupedKeys = new Set(groups.flatMap((group) => group.keys));
	const groupCards = groups
		.filter((group) => group.keys.some((key) => dataObject[key] != null))
			.map((group) => {
				const avg = averageForKeys(dataObject, group.averageKeys ?? group.keys);
				const validKeys = group.keys.filter((key) => dataObject[key] != null);
				const showDetailsAccordion = validKeys.length > 1;
				return html`<article class="metric-card metric-card-group">
					<div class="metric-key">${group.title}</div>
					<div class="metric-value">${avg == null ? "--" : `${formatValue(avg)} ${group.unit ?? ""}`}</div>
					${showDetailsAccordion ? html`<div class="metric-subtitle">Average</div>` : null}
					${showDetailsAccordion ? html`<details class="metric-accordion">
						<summary>Expand</summary>
						<div class="metric-details">
							${group.keys.map((key) => html`<div class="metric-detail-row">
								<span>${toMetricLabel(key)}</span>
								<span>${formatMetricValue(key, dataObject[key])}</span>
							</div>`)}
						</div>
					</details>` : null}
				</article>`;
			});

	const remainingCards = includeRemaining
		? Object.entries(dataObject)
			.filter(([key]) => !groupedKeys.has(key))
			.map(([key, value]) => html`<article class="metric-card">
				<div class="metric-key">${key}</div>
				<div class="metric-value">${formatMetricValue(key, value)}</div>
			</article>`)
		: [];

	return html`<section class="section">
		<h2>${title}</h2>
		${timeValue ? html`<p class="time-note">Last Forecast Time Update: ${formatValue(timeValue)}</p>` : null}
		${hourlyUpdateTime ? html`<p class="time-note">Last Hourly Update: ${formatValue(hourlyUpdateTime)}</p>` : null}
		<div class="cards-grid">
			${groupCards}
			${remainingCards}
		</div>
	</section>`;
}

function buildSectionCards(title, dataObject, timeValue = null, hourlyUpdateTime = null) {
	const entries = Object.entries(dataObject).filter(([key]) => key !== "time");
	return html`<section class="section">
		<h2>${title}</h2>
		${timeValue ? html`<p class="time-note">Last Forecast Time Update: ${formatValue(timeValue)}</p>` : null}
		${hourlyUpdateTime ? html`<p class="time-note">Last Hourly Update: ${formatValue(hourlyUpdateTime)}</p>` : null}
		<div class="cards-grid">
			${entries.map(([key, value]) => html`<article class="metric-card">
				<div class="metric-key">${displayLabelForKey(key)}</div>
				<div class="metric-value">${formatMetricValue(key, value)}</div>
			</article>`)}
		</div>
	</section>`;
}

function buildToggleSectionCards(title, dataObject, timeValue = null) {
	const entries = Object.entries(dataObject).filter(([key]) => key !== "time");
	return html`<section class="section">
		<details class="secondary-toggle" ontoggle="syncSecondaryToggleLabel(this)">
			<summary>Show all</summary>
			<div class="cards-grid secondary-cards">
				${entries.map(([key, value]) => html`<article class="metric-card">
					<div class="metric-key">${displayLabelForKey(key)}</div>
					<div class="metric-value">${formatMetricValue(key, value)}</div>
				</article>`)}
			</div>
		</details>
	</section>`;
}

const gddPanel = html`<section class="section gdd-panel">
	<h2>Planting & Growth Tracker</h2>
	<div class="gdd-input">${gddCalculator}</div>
	<div class="gdd-stats">
		<article class="metric-card">
			<div class="metric-key">Daily GDD</div>
			<div class="metric-value" id="dailyGddValue">-- GDD</div>
		</article>
		<article class="metric-card">
			<div class="metric-key">Yearly GDD</div>
			<div class="metric-value" id="yearlyGddValue">-- GDD</div>
		</article>
	</div>
</section>`;

const highLowTextCards = html`<section class="section">
	<div class="gdd-stats">
		<article class="metric-card">
			<div class="metric-key">Today's Highest Temp</div>
			<div class="metric-value">${formatValue(todayHighC)} °C</div>
		</article>
		<article class="metric-card">
			<div class="metric-key">Today's Lowest Temp</div>
			<div class="metric-value">${formatValue(todayLowC)} °C</div>
		</article>
	</div>
</section>`;

const latestHourlyIndex = weatherData.hourly.time.length - 1;
const latestDailyIndex = weatherData.daily.time.length - 1;
const lastHourlyUpdateTime = weatherData.current?.time ?? weatherData.hourly.time[latestHourlyIndex];

const latestHourlyData = Object.fromEntries(
	Object.entries(weatherData.hourly)
		.filter(([key]) => key !== "time")
		.map(([key, values]) => [key, values?.[latestHourlyIndex]])
);

const latestDailyData = Object.fromEntries(
	Object.entries(weatherData.daily)
		.filter(([key]) => key !== "time")
		.map(([key, values]) => [key, values?.[latestDailyIndex]])
);

const cloudCoverTotal = (weatherData.hourly.cloud_cover ?? [])
	.filter((value) => Number.isFinite(value))
	.reduce((sum, value) => sum + value, 0);

const sunshineDurationWeeklyHours = (weatherData.daily.sunshine_duration ?? [])
	.filter((value) => Number.isFinite(value))
	.reduce((sum, value) => sum + value, 0) / 3600;

const sunshineDurationDailyHours = Number.isFinite(latestDailyData.sunshine_duration)
	? latestDailyData.sunshine_duration / 3600
	: null;

const hourlyWithTotals = {
	...latestHourlyData,
	cloud_cover_total: cloudCoverTotal
};

const {sunshine_duration: _sunshineDurationSeconds, ...latestDailyDataNoSun} = latestDailyData;

const dailyWithTotals = {
	...latestDailyDataNoSun,
	sunshine_duration_daily_hours: sunshineDurationDailyHours,
	sunshine_duration_weekly_hours: sunshineDurationWeeklyHours
};

const combinedLatestData = {
	...Object.fromEntries(Object.entries(weatherData.current).filter(([key]) => key !== "time")),
	...latestHourlyData,
	...dailyWithTotals,
	cloud_cover_total: cloudCoverTotal
};

const primaryKeys = new Set(primaryMetricGroups.flatMap((group) => group.keys));
const secondaryData = Object.fromEntries(
	Object.entries(combinedLatestData).filter(([key]) => !primaryKeys.has(key) && key !== "showers" && key !== "visibility")
);

const cardsView = html`<div class="dashboard">
	${buildGroupedCards("Garden Weather Essentials", combinedLatestData, primaryMetricGroups, weatherData.hourly.time[latestHourlyIndex], lastHourlyUpdateTime, false)}
	${buildToggleSectionCards("Secondary", secondaryData, weatherData.hourly.time[latestHourlyIndex])}
</div>`;

/* Here I learned how to create automatic image slideshows in JavaScript: https://www.w3schools.com/w3css/w3css_slideshow.asp */
const slideshowImages = [
  FileAttachment("img/img1.jpg").href,
  FileAttachment("img/img2.jpg").href,
  FileAttachment("img/img3.png").href,
  FileAttachment("img/img4.jpg").href,
  FileAttachment("img/img5.jpg").href,
];

const slideshowImageUrls = await Promise.all(slideshowImages);

const slideshowView = html`<section class="slideshow-wrap">
	<div class="slideshow-frame">
		${slideshowImageUrls.map((src, idx) => html`<img class="mySlides" src=${src} alt=${`Slide ${idx + 1}`}>`)}
	</div>
</section>`;

let myIndex = 0;
function carousel() {
	const slides = slideshowView.querySelectorAll(".mySlides");
	if (!slides.length) return;
	for (const slide of slides) slide.style.display = "none";
	myIndex += 1;
	if (myIndex > slides.length) myIndex = 1;
	slides[myIndex - 1].style.display = "block";
}
carousel();
setInterval(carousel, 2000);


```
<div class="hero-intro">
	<h1>GrowSync</h1>
	<p>Weather insights that supports Toronto gardeners and farmers grow smarter 🌱</p>
</div>

${slideshowView}

${gddPanel}

<div class="section-title">Temperature Insights</div>

${highLowTextCards}

<div class="chart-scroll">
	<div class="chart-scroll-inner">
		${dailyHighLowChart}
	</div>
</div>

${cardsView}

<style>
@import url('https://fonts.googleapis.com/css2?family=Poppins:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&display=swap');

.poppins-light {
  font-family: "Poppins", sans-serif;
  font-weight: 300;
  font-style: normal;
}

.poppins-regular {
  font-family: "Poppins", sans-serif;
  font-weight: 400;
  font-style: normal;
}

.poppins-semibold {
  font-family: "Poppins", sans-serif;
  font-weight: 600;
  font-style: normal;
}

.poppins-bold {
  font-family: "Poppins", sans-serif;
  font-weight: 700;
  font-style: normal;
}

.poppins-extrabold {
  font-family: "Poppins", sans-serif;
  font-weight: 800;
  font-style: normal;
}

html{
	background-color: #f6f6f6;
}
body, p {
  color: #000000;
  font-family: "Poppins", sans-serif;
  font-weight: 400;
}

p {
  font-size: 1rem;
  font-weight: 400;
}

h2 {
  font-weight: 700; 
  font-size: 1.5rem;
}

.dashboard {
	display: grid;
	gap: 1rem;
}

.hero-intro {
	text-align: center;
}

.hero-intro h1 {
  font-weight: 800;
  font-size: 3rem;
  color: #868c3e;
}

.hero-intro p {
  font-weight: 400;
}

#plantingAdvice {
  font-weight: 400;
  font-size: 1rem;
  line-height: 1.5;
  margin-top: 0.5rem;
}

.slideshow-wrap {
	margin: 0 auto 1rem;
	text-align: center;
}

.slideshow-title {
	margin: 0 0 0.6rem;
	font-size: 1.2rem;
}

.slideshow-frame {
	max-width: 780px;
	height: 200px;
	margin: 0 auto;
	border-radius: 12px;
	overflow: hidden;
	background: #F5f5F5;
}

.chart-scroll {
	overflow-x: auto;
	overflow-y: hidden;
	-webkit-overflow-scrolling: touch;
	padding-bottom: 0.5rem;
	width: 100%;
}

.chart-scroll-inner {
	width: fit-content;
	min-width: max-content;
}

.chart-scroll svg {
	display: block;
	max-width: none;
}

.mySlides {
	width: 100%; 
	height: 100%; 
	object-fit: cover;
	display: none;
}

.secondary-toggle summary {
	cursor: pointer;
	font-weight: 700;
	color: #ffffff;
	text-align: center;
	list-style: none;
	display: inline-flex;
	align-items: center;
	gap: 0.35rem;
	margin-top: 0.85rem;
	padding: 0.55rem 1.2rem;
	border: 1px solid #606523;
	border-radius: 999px;
	background-color: #606523;
}

.secondary-toggle[open] summary {
	margin-bottom: 0.6rem;
}

.secondary-toggle summary::-webkit-details-marker {
	display: none;
}

.secondary-toggle summary::after {
	content: none;
}

.secondary-cards {
	margin-top: 0.25rem;
}

.secondary-toggle {
	display: block;
	text-align: center;
}

.secondary-toggle .secondary-cards {
	text-align: left;
}

.section h2 {
	margin-top: 15px;
	margin: 0 0 0.4rem;
}

.section-title {
	margin: 0 0 0.4rem;
	font-weight: 700;
	font-size: 1.1rem;
}

.time-note {
	margin: 0 0 0.6rem;
	color: #7b7b7b;
	font-size: 0.9rem;
}

.gdd-panel {
	display: grid;
	gap: 0.75rem;
}

.gdd-input {
	max-width: 520px;
	width: 100%;
}

.gdd-calculator {
	display: grid;
	gap: 0.6rem;
	border: 1px solid #d4d4d4;
	border-radius: 12px;
	padding: 10px;
	background-color: #ffffff;
}

.gdd-calculator p {
	margin: 0;
	font-weight: 400;
}

.gdd-calculator .planting-advice {
	font-weight: 400;
}

.germination-key {
	display: flex;
	gap: 0;
	margin-top: 0.2rem;
	align-items: center;
	border-radius: 999px;
	overflow: hidden;
}

.germination-key-item {
	flex: 1 1 0;
	height: 0.95rem;
	border: none;
	background: var(--germination-key-color);
	position: relative;
	opacity: 1;
	filter: none;
	transition: opacity 0.2s ease, filter 0.2s ease;
}

.germination-key-item + .germination-key-item {
	box-shadow: inset 1px 0 0 rgba(255, 250, 241, 0.25);
}

.germination-key.has-active .germination-key-item:not(.active) {
	opacity: 0.26;
	filter: grayscale(1);
}

.germination-key-item.active {
	opacity: 1;
	filter: none;
}

.tab {
	overflow: hidden;
	border: none;
	background-color: #ffffff;
	border-radius: 10px;
	display: inline-flex;
	gap: 0.25rem;
	padding: 0;
}

.tab button {
	background-color: inherit;
	border: none;
	outline: none;
	cursor: pointer;
	padding: 8px 14px;
	transition: 0.3s;
	border-radius: 999px;
	color: #000000;
	font-size: 0.9rem;
}

.tab button:hover {
	background-color: #e9e9e9;
}

.tab button.active {
	background-color: #606523;
	color: #ffffff;
}

.tabcontent {
	display: none;
	padding: 6px 0;
}

.gdd-input-row {
	display: grid;
	grid-template-columns: 1fr auto;
	gap: 0.5rem;
	align-items: center;
	border: none;
	border-radius: 0;
	padding: 0;
	background-color: transparent;
}

.crop-grid {
	display: flex;
	flex-wrap: wrap;
	gap: 0.5rem;
	transition: max-height 0.25s ease;
}

.crop-picker {
	--crop-grid-collapsed-height: 136px;
	display: grid;
	justify-items: center;
}

.crop-picker[data-expanded="false"] .crop-grid {
	max-height: var(--crop-grid-collapsed-height);
	overflow: hidden;
}

.crop-button {
	padding: 8px 12px;
	min-height: 40px;
	border-radius: 10px;
	border: 1px solid #d4d4d4;
	background-color: #ffffff;
	color: #505050;
	font-size: 0.9rem;
	line-height: 1.2;
}

.crop-button.active {
	background-color: #606523;
	color: #ffffff;
}

.crop-toggle {
	margin-top: 0.85rem;
	padding: 0.55rem 1.2rem;
	border: 1px solid #606523;
	border-radius: 999px;
	background-color: #606523;
	color: #ffffff;
	cursor: pointer;
}

.crop-toggle[hidden] {
	display: none;
}

.gdd-calculator input, .gdd-input-row .gdd-action-button {
  padding: 10px;
  border-radius: 10px;
  height: 42px; 
  font-size: 0.95rem;
  border: 1px solid #d4d4d4;
  background-color: #ffffff;
  color: #505050;
  box-sizing: border-box;
}

.gdd-input-row .gdd-action-button {
  background-color: #606523;
  color: #ffffff;
  border: none;
  cursor: pointer;
}

.gdd-stats {
	display: grid;
	grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
	gap: 0.6rem;
}

.cards-grid {
	display: grid;
	grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
	gap: 0.6rem;
}

.metric-card {
	border: 1px solid #d4d4d4;
	border-radius: 10px;
	padding: 0.6rem 0.7rem;
	background: #ffffff;
}

.metric-key {
	font-size: 0.82rem;
	color: #7B7B7B;
	margin-bottom: 0.2rem;
}

.metric-value {
	font-weight: 600;
	font-size: 1rem;
	color: #000000;
}

.metric-card-group .metric-value {
	font-size: 1.25rem;
}

.metric-card,input, button {
  background-color: #ffffff;
}

.metric-subtitle {
	font-size: 0.76rem;
	color: #7B7B7B;
	margin-top: -0.1rem;
	margin-bottom: 0.45rem;
}

.metric-details {
	border-top: 1px solid #d4d4d4;
	padding-top: 0.4rem;
	display: grid;
	gap: 0.25rem;
}

.metric-accordion summary {
	cursor: pointer;
	font-size: 0.8rem;
	margin-bottom: 0.35rem;
	list-style: none;
	display: inline-flex;
	align-items: center;
	gap: 0.35rem;
}

.metric-accordion summary {
  color: #7b7b7b;
}


.metric-accordion[open] summary {
	margin-bottom: 0.45rem;
}

.metric-accordion summary::-webkit-details-marker {
	display: none;
}

.metric-accordion summary::after {
	content: "▸";
	display: inline-block;
	transform: translateY(-0.02em);
}

.metric-accordion[open] summary::after {
	content: "▾";
}

.metric-detail-row {
	display: flex;
	justify-content: space-between;
	gap: 0.6rem;
	font-size: 0.82rem;
	color: #505050;
}

@media (max-width: 640px) {
	.hero-intro h1 {
		font-size: 1.6rem;
		margin: 0 0 0.35rem;
	}

	.hero-intro p {
		font-size: 0.95rem;
		margin: 0 0 0.8rem;
	}

	.section-title {
		font-size: 1rem;
	}

	.section h2 {
		font-size: 1rem;
	}

	.time-note {
		font-size: 0.82rem;
	}

	.gdd-calculator input,
	.gdd-calculator button {
		font-size: 0.9rem;
	}

	.gdd-input-row {
		grid-template-columns: 1fr;
	}

	.tab button,
	.crop-button {
		font-size: 0.85rem;
	}

	.cards-grid {
		grid-template-columns: 1fr;
	}

	.metric-card {
		padding: 0.55rem 0.6rem;
	}

	.metric-key {
		font-size: 0.76rem;
	}

	.metric-value {
		font-size: 0.95rem;
	}

	.metric-card-group .metric-value {
		font-size: 1.1rem;
	}

	.metric-subtitle,
	.metric-accordion summary,
	.metric-detail-row {
		font-size: 0.75rem;
	}
}
</style>
