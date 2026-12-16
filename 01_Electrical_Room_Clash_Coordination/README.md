# Project 01: Electrical MEP BIM Modeling & Structural Clash Coordination (IFC4)

## 1. Engineering Objective
Develop an intelligent **IFC4 Building Information Model (BIM)** for a commercial low-voltage (415V) Electrical Room, establishing ergonomic equipment clearances, overhead cable tray routing, and automated **hard-clash detection & resolution** against structural framing.

## 2. Visual Result & IFC4 Hierarchy
![Electrical MEP BIM Clash Resolution](./01_electrical_bim_clash_resolved.png)

## 3. Scope & Technical Specifications
* **BIM Standard & Tools:** `IFC4` Schema authored in **BonsaiBIM (BlenderBIM)** using metric coordinates (`Z = 0.0 m` Finished Floor Level).
* **Electrical Equipment (`IfcElectricDistributionBoard`):**
  * **`MDB-01_415V_400A` (`SWITCHBOARD`):** `1200 x 400 x 1800 mm` floor/plinth-mounted main board with `1.2 m` front & side maintenance access (`IEC 60364 / NEC 110.26`).
  * **`DB-01_100A` (`DISTRIBUTIONBOARD`):** `600 x 250 x 900 mm` wall-mounted sub-panel centered at `Z = 1.40 m` ergonomic breaker reach height.
* **Cable Management (`IfcCableCarrierSegment`):**
  * **`CT-01_Overhead_300x100`:** `300 x 100 mm` perforated overhead cable tray spanning `5.5 m` from `MDB-01` to `DB-01`.
  * **`CT-02_Riser_Drop_DB01`:** Vertical cable tray drop connecting the overhead route cleanly into `DB-01`.

## 4. Clash Detection & Resolution Log (Navisworks Workflow)

| Clash ID | Clashing Elements | Clash Type | Initial Condition | Engineering Resolution | Final Clearance |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`CL-01`** | `CT-01_Overhead_300x100` vs. `STR_Beam_01` (`IfcBeam`) | **Hard Clash** | Cable tray routed at `Z = 2.80 m` intersected the `350 x 400 mm` structural beam (`soffit at Z = 2.60 m`). | Lowered overhead cable tray elevation to **`Z = 2.45 m`** and adjusted vertical riser `CT-02` (`Z = 2.17 m`) to preserve continuity. | **`150 mm` clear gap** below beam soffit & **`2.40 m` headroom** above floor. |
