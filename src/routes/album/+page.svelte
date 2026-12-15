<script lang="ts">
  import { Overlay } from "@nubolab-ffwd/svelte-fluent"
  import { Fa, FaLayers } from "svelte-fa"
  import { faX } from "@fortawesome/free-solid-svg-icons/faX"
  import { faChevronLeft } from "@fortawesome/free-solid-svg-icons/faChevronLeft"
  import { faChevronRight } from "@fortawesome/free-solid-svg-icons/faChevronRight"
  import { asset } from "$app/paths"
  import { t } from "../../store/locale.svelte"
  import Link from "../../components/Link.svelte"
  import Gallery, { type GalleryPhoto } from "../../components/Gallery.svelte"
  import { photoFilenames } from "../../data/photos"

  const GCS_BASE = "https://storage.googleapis.com/gambiconf-2026-photos"

  const getFilename = (url: string) => url.split("/").pop()?.split("?")[0] ?? ""

  const focusPoint: Record<string, string> = {
    "day2-101151-DSC09260.jpg": "15% 50%",
    "day2-101207-DSC09262.jpg": "10% 50%",
    "day2-101253-DSC09265.jpg": "0% 50%",
    "day2-101327-DSC09268.jpg": "50% 0%",
    "day2-101347-DSC09269.jpg": "0% 50%",
    "day2-101352-DSC09270.jpg": "0% 50%",
    "day2-105505-DSC09272.jpg": "0% 50%",
    "day2-105512-DSC09273.jpg": "0% 50%",
    "day2-105525-DSC09274.jpg": "50% 0%",
    "day2-105712-DSC09279.jpg": "100% 50%",
    "day2-105733-DSC09281.jpg": "100% 50%",
    "day2-105757-DSC09282.jpg": "100% 50%",
    "day2-105913-DSC09286.jpg": "100% 50%",
    "day2-105934-DSC09287.jpg": "80% 50%",
    "day2-111849-DSC08922.jpg": "5% 50%",
    "day2-112044-DSC08926.jpg": "25% 50%",
    "day2-112153-DSC08928.jpg": "35% 50%",
    "day2-112311-DSC08932.jpg": "50% 0%",
    "day2-112321-DSC08933.jpg": "50% 0%",
    "day2-112350-DSC08936.jpg": "65% 50%",
    "day2-113914-DSC09289.jpg": "0% 50%",
    "day2-114131-DSC09302.jpg": "35% 50%",
    "day2-114157-DSC09305.jpg": "75% 50%",
    "day2-114320-DSC09312.jpg": "25% 50%",
    "day2-114346-DSC09314.jpg": "5% 50%",
    "day2-114352-DSC09315.jpg": "10% 50%",
    "day2-114408-DSC09318.jpg": "100% 50%",
    "day2-114509-DSC09320.jpg": "100% 50%",
    "day2-114523-DSC09321.jpg": "0% 50%",
    "day2-114602-DSC09324.jpg": "0% 50%",
    "day2-114621-DSC09325.jpg": "90% 50%",
    "day2-114712-DSC09326.jpg": "90% 50%",
    "day2-114713-DSC09327.jpg": "100% 50%",
    "day2-114715-DSC09328.jpg": "100% 50%",
    "day2-114914-DSC09330.jpg": "70% 50%",
    "day2-114917-DSC09331.jpg": "35% 50%",
    "day2-114953-DSC09334.jpg": "30% 50%",
    "day2-114957-DSC09335.jpg": "65% 50%",
    "day2-115059-DSC09341.jpg": "95% 50%",
    "day2-115133-DSC09343.jpg": "0% 50%",
    "day2-115156-DSC09346.jpg": "65% 50%",
    "day2-115200-DSC09347.jpg": "0% 50%",
    "day2-115202-DSC08938.jpg": "100% 50%",
    "day2-115244-DSC09350.jpg": "10% 50%",
    "day2-115310-DSC08942.jpg": "50% 0%",
    "day2-115317-DSC08943.jpg": "50% 0%",
    "day2-115321-DSC08944.jpg": "50% 0%",
    "day2-115329-DSC08945.jpg": "50% 0%",
    "day2-115447-DSC08949.jpg": "25% 50%",
    "day2-115533-DSC08951.jpg": "50% 0%",
    "day2-115546-DSC08952.jpg": "100% 50%",
    "day2-115621-DSC09356.jpg": "0% 50%",
    "day2-115727-DSC09360.jpg": "0% 50%",
    "day2-115730-DSC09361.jpg": "60% 50%",
    "day2-120538-DSC08955.jpg": "100% 50%",
    "day2-123552-DSC08963.jpg": "100% 50%",
    "day2-123609-DSC08964.jpg": "100% 50%",
    "day2-123626-DSC08965.jpg": "60% 50%",
    "day2-123644-DSC08967.jpg": "80% 50%",
    "day2-123958-DSC08976.jpg": "100% 50%",
    "day2-124030-DSC08977.jpg": "85% 50%",
    "day2-124219-DSC08983.jpg": "20% 50%",
    "day2-135402-DSC09368.jpg": "100% 50%",
    "day2-135404-DSC09369.jpg": "0% 50%",
    "day2-135449-DSC09373.jpg": "50% 0%",
    "day2-135737-DSC09377.jpg": "5% 50%",
    "day2-142651-DSC09382.jpg": "0% 50%",
    "day2-142653-DSC09383.jpg": "0% 50%",
    "day2-142717-DSC09387.jpg": "15% 50%",
    "day2-142726-DSC09389.jpg": "65% 50%",
    "day2-142732-DSC09392.jpg": "15% 50%",
    "day2-142751-DSC09396.jpg": "0% 50%",
    "day2-142818-DSC09400.jpg": "25% 50%",
    "day2-142837-DSC09401.jpg": "95% 50%",
    "day2-142838-DSC09402.jpg": "95% 50%",
    "day2-142909-DSC09405.jpg": "0% 50%",
    "day2-142912-DSC09406.jpg": "35% 50%",
    "day2-142954-DSC09409.jpg": "100% 50%",
    "day2-143014-DSC09414.jpg": "100% 50%",
    "day2-143015-DSC09415.jpg": "100% 50%",
    "day2-143023-DSC09416.jpg": "10% 50%",
    "day2-143051-DSC09419.jpg": "90% 50%",
    "day2-143105-DSC09421.jpg": "100% 50%",
    "day2-143158-DSC09426.jpg": "20% 50%",
    "day2-143349-DSC09437.jpg": "100% 50%",
    "day2-143355-DSC09438.jpg": "80% 50%",
    "day2-143436-DSC09442.jpg": "0% 50%",
    "day2-144114-DSC09446.jpg": "100% 50%",
    "day2-144208-DSC09452.jpg": "85% 50%",
    "day2-144241-DSC09453.jpg": "50% 35%",
    "day2-152238-DSC09458.jpg": "35% 50%",
    "day2-152304-DSC09461.jpg": "35% 50%",
    "day2-152329-DSC09469.jpg": "40% 50%",
    "day2-152353-DSC09474.jpg": "0% 50%",
    "day2-152358-DSC09476.jpg": "5% 50%",
    "day2-152501-DSC09480.jpg": "100% 50%",
    "day2-152950-DSC09487.jpg": "5% 50%",
    "day2-153020-DSC09488.jpg": "35% 50%",
    "day2-153029-DSC09491.jpg": "100% 50%",
    "day2-153029-DSC09492.jpg": "100% 50%",
    "day2-153031-DSC09493.jpg": "100% 50%",
    "day2-153041-DSC09494.jpg": "20% 50%",
    "day2-153044-DSC09495.jpg": "30% 50%",
    "day2-153158-DSC09502.jpg": "10% 50%",
    "day2-153237-DSC09509.jpg": "80% 50%",
    "day2-153411-DSC09513.jpg": "30% 50%",
    "day2-153434-DSC09515.jpg": "90% 50%",
    "day2-153501-DSC09519.jpg": "90% 50%",
    "day2-153519-DSC09521.jpg": "75% 50%",
    "day2-153658-DSC09523.jpg": "70% 50%",
    "day2-154302-DSC09526.jpg": "10% 50%",
    "day2-154427-DSC08984.jpg": "0% 50%",
    "day2-154431-DSC09530.jpg": "50% 0%",
    "day2-154432-DSC08985.jpg": "0% 50%",
    "day2-154519-DSC08986.jpg": "30% 50%",
    "day2-154535-DSC09537.jpg": "100% 50%",
    "day2-154718-DSC08993.jpg": "85% 50%",
    "day2-155240-DSC09549.jpg": "70% 50%",
    "day2-155524-DSC08997.jpg": "75% 50%",
    "day2-155746-DSC08998.jpg": "65% 50%",
    "day2-155830-DSC09000.jpg": "50% 0%",
    "day2-160035-DSC09551.jpg": "90% 50%",
    "day2-160050-DSC09552.jpg": "70% 50%",
    "day2-160052-DSC09553.jpg": "0% 50%",
    "day2-160058-DSC09555.jpg": "35% 50%",
    "day2-160122-DSC09557.jpg": "75% 50%",
    "day2-160124-DSC09558.jpg": "75% 50%",
    "day2-160212-DSC09560.jpg": "35% 50%",
    "day2-160219-DSC09561.jpg": "80% 50%",
    "day2-160235-DSC09564.jpg": "15% 50%",
    "day2-160308-DSC09566.jpg": "15% 50%",
    "day2-160330-DSC09567.jpg": "80% 50%",
    "day2-160335-DSC09568.jpg": "65% 50%",
    "day2-160410-DSC09569.jpg": "5% 50%",
    "day2-160413-DSC09570.jpg": "5% 50%",
    "day2-160610-DSC09577.jpg": "35% 50%",
    "day2-160618-DSC09578.jpg": "30% 50%",
    "day2-160636-DSC09580.jpg": "5% 50%",
    "day2-160638-DSC09581.jpg": "75% 50%",
    "day2-160657-DSC09584.jpg": "15% 50%",
    "day2-160659-DSC09585.jpg": "15% 50%",
    "day2-160730-DSC09586.jpg": "15% 50%",
    "day2-160834-DSC09588.jpg": "85% 50%",
    "day2-160949-DSC09599.jpg": "35% 50%",
    "day2-161029-DSC09603.jpg": "35% 50%",
    "day2-161036-DSC09606.jpg": "35% 50%",
    "day2-161115-DSC09613.jpg": "70% 50%",
    "day2-161116-DSC09614.jpg": "100% 50%",
    "day2-161219-DSC09623.jpg": "25% 50%",
    "day2-161228-DSC09624.jpg": "50% 10%",
    "day2-161235-DSC09625.jpg": "90% 50%",
    "day2-161353-DSC09634.jpg": "65% 50%",
    "day2-161407-DSC09635.jpg": "0% 50%",
    "day2-161819-DSC09644.jpg": "70% 50%",
    "day2-171700-DSC09649.jpg": "0% 50%",
    "day2-171753-DSC09653.jpg": "0% 50%",
    "day2-172221-DSC09006.jpg": "10% 50%",
    "day2-172306-DSC09008.jpg": "100% 50%",
    "day2-172839-DSC09016.jpg": "70% 50%",
    "day2-181009-DSC09663.jpg": "15% 50%",
    "day2-181131-DSC09674.jpg": "85% 50%",
    "day2-181146-DSC09676.jpg": "35% 50%",
    "day2-181245-DSC09683.jpg": "0% 50%",
    "day2-181304-DSC09687.jpg": "25% 50%",
    "day2-181328-DSC09692.jpg": "0% 50%",
    "day2-181356-DSC09693.jpg": "35% 50%",
    "day2-181554-DSC09699.jpg": "0% 50%",
    "day2-181750-DSC09706.jpg": "100% 50%",
    "day2-181819-DSC09710.jpg": "90% 50%",
    "day2-181819-DSC09711.jpg": "90% 50%",
    "day2-182117-DSC09724.jpg": "65% 50%",
    "day2-182537-DSC09732.jpg": "30% 50%",
    "day2-182648-DSC09738.jpg": "30% 50%",
    "day2-182651-DSC09739.jpg": "15% 50%",
    "day2-182720-DSC09745.jpg": "35% 50%",
    "day2-182733-DSC09746.jpg": "0% 50%",
    "day2-182736-DSC09747.jpg": "0% 50%",
    "day2-182754-DSC09748.jpg": "100% 50%",
    "day2-182825-DSC09750.jpg": "100% 50%",
    "day2-182831-DSC09752.jpg": "0% 50%",
    "day2-182831-DSC09753.jpg": "20% 50%",
    "day2-182908-DSC09765.jpg": "5% 50%",
    "day2-183059-DSC09781.jpg": "5% 50%",
    "day2-183100-DSC09782.jpg": "5% 50%",
    "day2-183109-DSC09783.jpg": "5% 50%",
    "day2-183150-DSC09786.jpg": "50% 10%",
    "day2-183313-DSC09789.jpg": "90% 50%",
    "day2-183326-DSC09790.jpg": "0% 50%",
    "day2-183329-DSC09791.jpg": "0% 50%",
    "day2-183409-DSC09792.jpg": "0% 50%",
    "day2-183504-DSC09795.jpg": "0% 50%",
    "day2-183637-DSC09797.jpg": "0% 50%",
    "day2-183639-DSC09798.jpg": "0% 50%",
    "day2-183804-DSC09799.jpg": "10% 50%",
    "day2-183905-DSC09801.jpg": "65% 50%",
    "day2-184225-DSC09809.jpg": "85% 50%",
    "day2-184648-DSC09810.jpg": "95% 50%",
    "day2-190042-DSC09813.jpg": "30% 50%",
    "day2-190610-DSC09815.jpg": "35% 50%",
    "day2-190957-DSC09816.jpg": "0% 50%",
    "day2-191002-DSC09818.jpg": "0% 50%",
    "day2-191128-DSC09024.jpg": "10% 50%",
    "day2-191310-DSC09029.jpg": "0% 50%",
    "day2-191322-DSC09030.jpg": "50% 5%",
    "day2-192409-DSC09034.jpg": "5% 50%",
    "day2-192437-DSC09035.jpg": "95% 50%",
    "day2-192520-DSC09036.jpg": "0% 50%",
    "day2-192525-DSC09037.jpg": "5% 50%",
    "day2-192819-DSC09042.jpg": "0% 50%",
    "day2-193022-DSC09829.jpg": "100% 50%",
    "day2-193042-DSC09831.jpg": "0% 50%",
    "day2-193046-DSC09832.jpg": "100% 50%",
    "day2-193101-DSC09833.jpg": "0% 50%",
    "day2-193221-DSC09047.jpg": "0% 50%",
    "day2-193420-DSC09837.jpg": "0% 50%",
    "day2-193421-DSC09838.jpg": "5% 50%",
    "day2-194450-DSC09051.jpg": "35% 50%",
    "day2-194909-DSC09052.jpg": "90% 50%",
    "day2-194932-DSC09053.jpg": "25% 50%",
    "day2-194956-DSC09054.jpg": "25% 50%",
    "day2-195032-DSC09055.jpg": "35% 50%",
    "day2-195354-DSC09058.jpg": "30% 50%",
    "day2-195523-DSC09060.jpg": "0% 50%",
    "day2-203351-IMG_8240.jpg": "0% 30%",
    "day2-203353-IMG_8241.jpg": "50% 0%",
    "day2-203353-IMG_8242.jpg": "50% 0%",
    "day3-152916-DSC01041.jpg": "100% 50%",
    "day3-153014-DSC01043.jpg": "0% 50%",
    "day3-153050-DSC01049.jpg": "85% 50%",
    "day3-153220-DSC01059.jpg": "5% 50%",
    "day3-153502-DSC01069.jpg": "10% 50%",
    "day3-153542-DSC01071.jpg": "15% 50%",
    "day3-153548-DSC01072.jpg": "0% 50%",
    "day3-170751-camera-batch-851BBE1E-8798-4B06-9921-57DEF45C68F8.jpg": "40% 50%",
    "day3-171145-DSC01094.jpg": "50% 5%",
    "day3-171157-DSC01095.jpg": "50% 5%",
    "day3-171204-DSC01097.jpg": "50% 15%",
    "day3-171235-DSC01100.jpg": "50% 5%",
    "day3-171308-DSC01103.jpg": "50% 15%",
    "day3-171314-DSC01105.jpg": "50% 20%",
    "day3-191228-DSC09847.jpg": "35% 50%",
    "day3-191255-DSC01112.jpg": "100% 50%",
    "day3-191352-DSC09851.jpg": "70% 50%",
    "day3-191427-DSC09854.jpg": "0% 50%",
    "day3-192416-DSC09856.jpg": "80% 50%",
    "day3-193719-DSC09064.jpg": "50% 35%",
    "day3-193923-DSC09067.jpg": "15% 50%",
    "day3-194154-DSC09071.jpg": "15% 50%",
    "day3-194206-DSC09072.jpg": "50% 5%",
    "day3-194227-DSC09073.jpg": "65% 50%",
    "day3-194249-DSC09074.jpg": "20% 50%",
    "day3-194309-DSC09860.jpg": "10% 50%",
    "day3-191240-DSC01110.jpg": "0% 30%",
    "day3-191311-DSC01113.jpg": "0% 30%",
    "day3-194326-DSC09861.jpg": "5% 50%",
    "day3-194330-DSC09862.jpg": "0% 50%",
    "day3-194902-DSC09863.jpg": "20% 50%",
    "day3-202403-DSC09076.jpg": "75% 50%",
    "day3-202426-DSC09077.jpg": "70% 50%",
    "day3-202440-DSC09078.jpg": "80% 50%",
    "day3-202445-DSC09079.jpg": "65% 50%",
    "day3-210117-DSC09872.jpg": "100% 50%",
    "day3-210816-DSC09875.jpg": "5% 50%",
    "day3-210828-DSC09876.jpg": "0% 30%",
    "day3-210831-DSC09877.jpg": "0% 50%",
    "day3-210836-DSC09878.jpg": "50% 24%",
    "day3-210836-DSC09879.jpg": "0% 30%",
    "day3-210905-DSC09881.jpg": "100% 50%",
    "day3-210911-DSC09882.jpg": "15% 50%",
    "day3-212918-DSC09899.jpg": "50% 16%",
    "day3-232258-IMG_8261.jpg": "0% 30%",
  }

  const photos: GalleryPhoto[] = photoFilenames.map((filename) => ({
    src: asset(`/photos/${filename}`),
    alt: t("album--photo-alt"),
    focusPoint: focusPoint[filename] ?? null,
  }))

  let isMobile = $state(false)
  const columnCount = $derived(isMobile ? 2 : 4)

  const updateColumnCount = () => {
    isMobile = window.innerWidth <= 768
  }

  $effect(() => {
    updateColumnCount()
  })

  let selectedPhoto: string | null = $state(null)
  let isImageLoading = $state(false)

  const findCurrentIndex = (photoUrl: string) =>
    photos.findIndex((p) => photoUrl.includes(getFilename(p.src)))

  const showPhotoAtIndex = (index: number) => {
    const photo = photos[index]
    if (!photo) return
    selectedPhoto = `${GCS_BASE}/${getFilename(photo.src)}`
    isImageLoading = true
  }

  const handlePhotoClick = (photo: GalleryPhoto) => {
    selectedPhoto = `${GCS_BASE}/${getFilename(photo.src)}`
    isImageLoading = true
  }

  const handleClose = () => {
    selectedPhoto = null
    isImageLoading = false
  }

  const handlePreviousPhoto = () => {
    const current = selectedPhoto
    if (!current) return
    const index = findCurrentIndex(current)
    if (index === -1) return
    showPhotoAtIndex(index === 0 ? photos.length - 1 : index - 1)
  }

  const handleNextPhoto = () => {
    const current = selectedPhoto
    if (!current) return
    const index = findCurrentIndex(current)
    if (index === -1) return
    showPhotoAtIndex(index === photos.length - 1 ? 0 : index + 1)
  }

  const handleKeydown = (e: KeyboardEvent) => {
    if (!selectedPhoto) return
    if (e.key === "Escape") handleClose()
    else if (e.key === "ArrowRight") handleNextPhoto()
    else if (e.key === "ArrowLeft") handlePreviousPhoto()
  }
</script>

<svelte:window onkeydown={handleKeydown} onresize={updateColumnCount} />

{#if selectedPhoto}
  <button
    type="button"
    class="selected-photo-background"
    onclick={handleClose}
    aria-label={t("album--close-photo")}
  ></button>

  <div class="selected-photo-overlay">
    {#if isImageLoading}
      <div class="skeleton-loader"></div>
    {/if}
    <img
      src={selectedPhoto}
      alt={t("album--photo-alt")}
      onload={() => (isImageLoading = false)}
      style:display={isImageLoading ? "none" : "block"}
    />

    <button
      type="button"
      class="nav-button prev"
      onclick={handlePreviousPhoto}
      aria-label={t("album--previous-photo")}
    >
      <FaLayers size="2x">
        <Fa scale={0.8} icon={faChevronLeft} />
      </FaLayers>
    </button>

    <button
      type="button"
      class="nav-button next"
      onclick={handleNextPhoto}
      aria-label={t("album--next-photo")}
    >
      <FaLayers size="2x">
        <Fa scale={0.8} icon={faChevronRight} />
      </FaLayers>
    </button>

    <button type="button" class="close" onclick={handleClose} aria-label={t("album--close-photo")}>
      <FaLayers size="2x">
        <Fa scale={0.6} icon={faX} />
      </FaLayers>
    </button>
  </div>
{/if}

<section>
  <h1>{t("album--title")}</h1>

  <p>
    <Overlay id="album--description">
      <Link l10n="link-author-1" href="https://twitter.com/agaelebe" />
      <Link l10n="link-author-2" href="https://www.instagram.com/duckthemadquacker" />
      <Link
        l10n="link-download"
        href="https://storage.googleapis.com/gambiconf-2026-photos/gambiconf-2026-photos.zip"
      />
    </Overlay>
  </p>

  <p>
    <Overlay id="album--previous-editions">
      <Link l10n="link-2025" href="https://gambiconf.dev/2025/album" />
      <Link l10n="link-2024" href="https://gambiconf.dev/2024/album" />
      <Link l10n="link-2023" href="https://gambiconf.dev/2023/album" />
      <Link l10n="link-2022" href="https://gambiconf.dev/2022/album" />
    </Overlay>
  </p>

  <div class="gallery">
    <Gallery {photos} {columnCount} onPhotoClick={handlePhotoClick} />
  </div>
</section>

<style>
  :global(body) {
    background-position: center right;
    background-size: 100px;
  }

  section {
    margin: 16px;
  }

  h1 {
    margin-top: 75px;
  }

  .selected-photo-background {
    position: fixed;
    z-index: 1;

    width: 100vw;
    height: 100vh;
    top: 0;
    left: 0;

    background-color: rgba(0, 0, 0, 50%);
    border: none;
    cursor: pointer;
  }

  .selected-photo-overlay {
    /* Start below the fixed header so it never covers the modal. */
    --overlay-top: calc(var(--header-height) + 16px);

    position: fixed;
    z-index: 2;

    display: flex;
    justify-content: center;

    width: 90vw;
    top: var(--overlay-top);
    bottom: 5vh;
    left: 5vw;

    background-color: white;
    filter: drop-shadow(0px 17px 17px rgba(0, 0, 0, 40%));
  }

  @media screen and (min-width: 768px) {
    .selected-photo-overlay {
      /* On desktop the 80px logo hangs below the header (see Header.svelte). */
      --overlay-top: calc(var(--header-height) / 2 + 80px + 16px);
    }
  }

  .selected-photo-overlay img {
    padding: 15px;
    max-width: calc(100% - 30px);
    max-height: calc(100% - 30px);
    object-fit: contain;
  }

  .skeleton-loader {
    position: absolute;
    width: 80%;
    height: 80%;
    background: linear-gradient(90deg, #f0f0f0 25%, #e0e0e0 50%, #f0f0f0 75%);
    background-size: 200% 100%;
    animation: shimmer 1.5s infinite;
    border-radius: 4px;
  }

  @keyframes shimmer {
    0% {
      background-position: 200% 0;
    }
    100% {
      background-position: -200% 0;
    }
  }

  .close,
  .nav-button {
    position: absolute;
    background: none;
    border: none;
    padding: 0;
    cursor: pointer;
    color: inherit;

    filter: drop-shadow(0 0 2px white) drop-shadow(0 0 2px white) drop-shadow(0 0 2px white);
  }

  .close {
    right: 10px;
    translate: 20px -10px;
  }

  .nav-button {
    top: 50%;
  }

  .nav-button.prev {
    translate: -20px;
    left: 0;
  }

  .nav-button.next {
    translate: 20px;
    right: 0;
  }

  .gallery {
    max-width: calc(100vw - 32px);
  }
</style>
