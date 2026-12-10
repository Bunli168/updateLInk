# AI Somleng Pro — កម្មវិធីស្ទូឌីយោសំឡេង AI ខ្មែរ

**កំណែ 2.6.11 · 10 ធ្នូ 2026**

## ទាញយក

| ប្រព័ន្ធ | តម្រូវការ | កញ្ចប់ |
|---|---|---|
| macOS | Apple Silicon M1–M4, macOS 13+, RAM 16 GB ឡើងទៅ | [AI Somleng Pro for Mac](https://raw.githubusercontent.com/Bunli168/updateLInk/main/AI-Somleng-Pro-Mac-v2.6.11.zip) |
| Windows | Windows 10/11 64-bit, RAM 8 GB ឡើងទៅ | [AI Somleng Pro for Windows](https://raw.githubusercontent.com/Bunli168/updateLInk/main/AI-Somleng-Pro-Windows-v2.6.11.zip) |

អ្នកប្រើដែលមានកម្មវិធីរួចហើយ អាចអាប់ដេតពីក្នុងកម្មវិធី ឬទាញ [កញ្ចប់អាប់ដេត v2.6.11](https://raw.githubusercontent.com/Bunli168/updateLInk/main/AI-Somleng-Pro-Update-v2.6.11.zip)។

## ដំឡើង

- **Mac:** ពន្លា ZIP, រក្សា folder នៅទីតាំងអចិន្ត្រៃយ៍ រួចបើក `install.command`។ ដំឡើងដំបូងត្រូវការ Internet; ទំហំទំនេរ 25 GB ឡើងទៅត្រូវបានណែនាំសម្រាប់ម៉ូដែល AI។
- **Windows:** ពន្លា ZIP ដោយ `Extract All...` រួចបើក `install_windows.bat`។ Internet ត្រូវការសម្រាប់ការដំឡើងដំបូង។
- សម្រាប់ Offline Script លើ Windows៖ ដំឡើង Faster-Whisper ពី `API Keys & Hardware → Offline AI Add-ons`, ដំឡើង [Ollama](https://ollama.com/download/windows), រួចរត់ `ollama pull gemma3:4b`; ជម្រើស Offline នឹងបើកពេលទាំងពីររួចរាល់។
- បើ GPU មាន VRAM ទំនេរតិចជាងប្រហែល 8 GB, VoxCPM2 នឹងប្ដូរទៅ CPU ដោយស្វ័យប្រវត្តិ (យឺតជាង; worker រង់ចាំបានដល់ 15 នាទី; RAM 16 GB ឬច្រើនជាងនេះណែនាំ)។
- កញ្ចប់ដំឡើងមិនទាន់មាន Developer ID/Apple notarization ឬ Windows code-signing ទេ ដូច្នេះ Gatekeeper ឬ SmartScreen អាចបង្ហាញការព្រមាន។

**License:** ត្រូវការ License Key ដើម្បីប្រើមុខងារសំខាន់ៗ។ ពេលបើកលើកដំបូង កម្មវិធីបង្ហាញ Machine ID; សូមទាក់ទងអ្នកចែកចាយតាម [GitHub profile](https://github.com/Bunli168) ដើម្បីស្នើសុំ key។

សូមអាន `TERMS_AND_PRIVACY.md` ដែលភ្ជាប់ក្នុងកញ្ចប់។ Gemini API ត្រូវការគន្លឹះផ្ទាល់ខ្លួន ហើយការប្រើ API អាចមានកម្រៃ។ ការចម្លងសំឡេងត្រូវការការយល់ព្រមពីម្ចាស់សំឡេង។

## SHA-256

- Mac: `d7adb1e5e24988fe4b1a6effddf6e0758d167749eeaf6116aca51bb2fec8377d`
- Windows: `709255db7db829a25e97999e758594c6c50a18aff2667ad0f56ccce24e3f24a8`
- Update: `fed71a46b380817c337880f084ad49005256cad370190eb3aa4635d707256e0f`
